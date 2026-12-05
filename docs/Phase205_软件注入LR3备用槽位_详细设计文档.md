# aVisor Phase 205 详细设计：软件注入扩展 LR3 备用槽位

> 平台：QEMU virt / AArch64 EL2 / GICv3
> 前置阶段：Phase 7（LR 分工）、Phase 18（pending 队列）、Phase 103（LR 溢出队列）、Phase 203（PANIC 定位）
> 本阶段目标：消除「软件注入只使用 LR1」造成的单点饿死——LR1 被 active 状态虚拟中断长期占用时，pending 队列永久无法出队。

## 1. 背景

### 1.1 现象发现过程

Phase 203 追查间歇性 PANIC 时，为验证「迁移时 pending 队列非空」这一未覆盖场景，在 Guest 迁移 FINISH 前屏蔽 IRQ 并注入 3 个 SPI（52/53/54）。迁移前后队列字段均正确搬运（源 `h=0 t=3 c=3`，目标 `h=0 t=3 c=3`），但随后观察到异常：

在目标 VM 的 `virt_entering_vm()` 处加探针，统计 614,491 次进入中，有 307,226 次 `vgic_pending_count == 3`，且**每一次 `vgic_refill_pending()` 执行后计数都不变**。队列在整轮运行中从未被消费。

### 1.2 根因

`NR_VGIC_LRS` 当时为 3，LR 分工是：

| 槽位 | 用途 |
|---|---|
| LR0 | vtimer HW 映射 |
| LR1 | 纯软件注入 |
| LR2 | PCI INTx HW+EOI 映射 |

`vgic_inject_virq_raw()` 与 `vgic_refill_pending()` 的循环上界都是 `NR_VGIC_LRS - 1`，即 `i < 2`，实际只遍历到 `i = 1`。**软件注入只有一个可用槽位 LR1。**

而 Phase 192/194 的探针中断（`vINTID 101`）故意只写 EOIR、不写 DIR，使 LR1 长期停留在 active 状态。此时：

1. `vgic_refill_pending()` 读到 LR1 状态非 empty，`continue`；
2. 循环结束，没有任何槽位可写，直接返回；
3. 队列里的元素既不出队也不报错，形成静默饿死。

在同一优先级下这条路径永远不会自行恢复——LR1 被 active 条目占着，只有 Guest 写 DIR 才会释放，而 Guest 根本收不到后续中断。

## 2. 目标与非目标

目标：

- 软件注入不再只依赖单个 LR 槽位；
- LR1 被占用时能自动退到备用槽位，使 pending 队列可以继续出队；
- 在硬件 LR 数量不足时安全退化，不访问不存在的寄存器；
- 不改变 LR0（vtimer）与 LR2（PCI INTx）的既有映射语义。

非目标：实现 pending 队列的优先级抢占；改动 LR0/LR2 的硬件映射方式；实现维护中断（MI）驱动的补填。

## 3. 方案选择

| 方案 | 内容 | 结论 |
|---|---|---|
| A | 新增 LR3 作为软件槽位，LR1 优先、LR3 备用 | 采纳 |
| B | 让 `vgic_refill_pending()` 在 LR1 占用时抢占/覆写 LR1 | 否决：会丢弃 active 中断，破坏 split-EOI 语义 |
| C | 征用 LR2 | 否决：LR2 已绑定 PCI INTx 的 HW+EOI 映射 |
| D | 增大 `NR_VGIC_LRS` 到硬件上限（如 16） | 过度：修改 `vm_virt_state` 体积与迁移拷贝量，收益不明 |

采用方案 A。

## 4. 详细设计

### 4.1 硬件能力探测

GICv3 规范中 `ICH_VTR_EL2.ListRegs[5:0]` 表示**硬件实现的 LR 数量减 1**。`vgic_init()` 在清零 LR 之前先读取：

```c
uint64_t vtr = READ_SYSREG64(ICH_VTR_EL2);
unsigned int nlr = (unsigned int)(vtr & 0x3f) + 1;

if (nlr > NR_VGIC_LRS)
    nlr = NR_VGIC_LRS;
vgic_hw_nr_lrs = nlr;
```

`vgic_hw_nr_lrs` 是本阶段新增的文件内静态变量，是全模块唯一的、所有 LR 遍历的实际上界。

QEMU virt 实测 `ICH_VTR_EL2 = 0x90b80003`，`ListRegs = 3`，即硬件有 4 个 LR。对 `ICH_LR3_EL2` 做过写哨兵回读验证（写入 `0x5a5a000000000033`，回读 `0x5a58000000000033`，差异仅在 pINTID 保留位），确认寄存器真实存在且可写。

### 4.2 软件槽位判定

新增统一判定函数，避免各处各自维护"哪些 LR 是软件的"：

```c
static int vgic_lr_is_sw_slot(int idx)
{
    if (idx <= 0)                       /* LR0 = vtimer */
        return 0;
    if (idx >= (int)vgic_hw_nr_lrs)     /* 超出硬件实现 */
        return 0;
    return idx != 2;                    /* LR2 = PCI INTx */
}
```

### 4.3 遍历改造

六处原本硬编码 `i = 1; i < NR_VGIC_LRS - 1` 的循环，统一改为遍历软件槽位：

| 函数 | 作用 |
|---|---|
| `vgic_inject_virq_raw()` | 注入时找空闲槽位；都满则 push 入队 |
| `vgic_refill_pending()` | 出队补填 |
| `vgic_inject_saved()` | 向未运行 VM 的 saved state 注入 |
| `vgic_clear_pending_virq()` | Guest 写 ICPENDR 时清除 pending |
| `vgic_handle_dir()` | Guest 写 ICC_DIR 时去活 active 条目 |
| `vgic_is_virq_pending()` | 查询 pending |

循环体形如：

```c
for (int i = 1; i < (int)vgic_hw_nr_lrs; i++) {
    if (!vgic_lr_is_sw_slot(i))
        continue;
    ...
}
```

### 4.4 世界切换

`vgic_save_state()` / `vgic_restore_state()` 按硬件数量读写，越界槽位置 0：

```c
for (unsigned int i = 0; i < NR_VGIC_LRS; i++)
    state->gic_lr[i] = (i < vgic_hw_nr_lrs) ? read_lr((int)i) : 0;

for (unsigned int i = 0; i < vgic_hw_nr_lrs; i++)
    write_lr((int)i, state->gic_lr[i]);
```

这样 `struct vm_virt_state.gic_lr[NR_VGIC_LRS]` 的布局固定为 4 项，迁移 memcpy 语义不变；而在只有 3 个 LR 的硬件上不会触碰不存在的 LR3。

### 4.5 寄存器编码

`include/arch/aarch64/sysregs.h` 新增：

```c
#define ICH_LR3_EL2  S3_4_C12_C12_3 /* List Register 3 (软件注入第二槽位) */
#define NR_VGIC_LRS  4
```

### 4.6 观测接口扩展

`HVC_VGIC_LR_DUMP` 原本只导出 LR0/LR1/LR2 与 4 个控制寄存器，共 8 项，LR3 不可见，导致本阶段上线后无法直接观测备用槽位是否被使用。

接口扩展为 10 项：

| 索引 | 内容 |
|---|---|
| 0–2 | LR0 / LR1 / LR2 |
| 3–7 | VMCR / ELRSR / EISR / HCR / MISR |
| 8 | LR3 |
| 9 | 硬件实际 LR 数量 |

guest 侧 `lr_dump_buf` 同步扩到 10 项，并新增 `LR_DUMP_LR3`、`LR_DUMP_HW_NR` 两个索引常量。

hypervisor 侧通过 `vgic_get_lr3()` 读取，硬件 LR 少于 4 个时返回 0，避免访问不存在的 `ICH_LR3_EL2` 触发 UNDEF；`vgic_hw_lr_count()` 暴露运行时探测值，供 guest 侧区分「槽位未被使用」与「硬件没有该槽位」。

## 5. 架构

```mermaid
flowchart TD
    A[vgic_init] --> B[读 ICH_VTR_EL2.ListRegs]
    B --> C[vgic_hw_nr_lrs = min nlr, NR_VGIC_LRS]
    C --> D[按 nlr 清零 LR]

    E[vgic_inject_virq_raw] --> F{遍历软件槽位}
    F -->|LR1 空闲| G[写 LR1]
    F -->|LR1 占用, LR3 空闲| H[写 LR3]
    F -->|全占用| I[push 入 pending 队列]

    J[virt_entering_vm] --> K[vgic_restore_state]
    K --> L[vgic_refill_pending]
    L --> F
```

关键变化在最内层：注入与补填共用同一套槽位搜索逻辑，LR1 之后还有 LR3 可落。

## 6. 不变量

| 不变量 | 保证方式 |
|---|---|
| LR0 语义不变 | `vgic_lr_is_sw_slot` 对 `idx <= 0` 返回 0 |
| LR2 语义不变 | 判定函数排除 `idx == 2` |
| 不访问不存在的 LR | 所有遍历上界为 `vgic_hw_nr_lrs` |
| 迁移结构体布局不变 | `gic_lr[]` 固定 4 项，按硬件裁剪只在读写时生效 |
| 队列溢出行为不变 | 槽位全满时仍走 `vgic_pending_push`，容量 32 不变 |
| 同 vINTID 合并语义不变 | 去重判断保留在原循环体内 |

## 7. 错误处理

- 硬件 LR 少于 4 个：`vgic_hw_nr_lrs` 自动降到 3，软件注入退回仅 LR1，行为与改动前等价，不触发 UNDEF；
- 全部软件槽位占用且不可合并：`vgic_inject_virq_raw` 返回 `vgic_pending_push()` 的结果，队列满返回 -1，与原逻辑一致；
- `vgic_save_state` 中超出硬件的槽位写 0，`vgic_restore_state` 不写这些槽位。

## 8. 验证

### 8.1 构建

`make -B -f Makefile.virt -j2`：`build=0`，0 个 error。`vgic.c` 无新增 warning（日志中其余 warning 为既有）。

### 8.2 修复前基线

在 `virt_entering_vm()` 加临时探针，Guest 在迁移 FINISH 前屏蔽 IRQ 注入 SPI 52/53/54：

- 进入次数 614,491，其中 `c == 3` 共 307,226 次；
- 每次 `before c=3` → `after c=3`，队列零消费；
- LR1 内容 `0x90a0000000000065`（vINTID 101，active）。

### 8.3 修复后复验

同一探针、同一注入脚本：

```
c:2->2 lr1=0x90a0000000000065 lr3=0x50a0000000000034
```

LR3 承接了 LR1 让出的槽位，SPI 52（`0x34`）已处于 pending 状态，证明备用槽位生效。

队列计数仍可能停在 `c=2`，原因是 LR1 的 vINTID 101 与 LR3 的 SPI 52 优先级同为 `0xa0`，GIC 语义下同优先级不可抢占，剩余元素需等 Guest 处理完当前条目后才推进。这是正常行为，不是残留缺陷。

### 8.4 回归

5 轮 QEMU（`-smp 2 -m 1G -device edu`）：

| 轮次 | PANIC | FAIL | PASS |
|---|---|---|---|
| 1 | 0 | 0 | 107 |
| 2 | 0 | 0 | 106 |
| 3 | 0 | 0 | 106 |
| 4 | 0 | 0 | 109 |
| 5 | 0 | 0 | 105 |

PASS 在 105–109 间波动，为测试并行竞争导致的既有项目差异。每轮均正确输出 `vGIC: virtual CPU interface enabled (4 LRs, hw=4)`，无残留探针输出。

### 8.5 备用槽位功能用例

`probe_lr3_fallback()` 是常驻回归用例，不是临时探针：

1. 先对 vINTID 101 写一次 DIR，清掉前序用例（`probe_dir_nomatch`）可能残留的 active 条目；
2. 注入 101，其 handler 只做 EOIR 不做 DIR，使 LR1 停在 active；
3. 读 LR 快照确认 LR1 为 active；
4. 屏蔽 IRQ 后注入 54，**在开中断前**读回 LR3；
5. 断言第二次注入返回 0 且 54 落在 LR3。

第 4 步必须在 `daifclr` 之前读取：开中断后中断会被立刻取走并由 handler 完成 EOIR+DIR，LR3 已被清空，读到的是空值。

vm1、vm2 各执行一次，输出一致：

```
hw_lrs=4 ret_hold=0 LR1=90a0000000000065 ret_spill=0 LR3=50a0000000000036
PASSED: LR1 占用时注入落入 LR3
```

`0x36` 即 54，确认落在 LR3。硬件 LR 不足 4 个时该用例输出 `SKIPPED` 而非 `FAILED`，避免在只有 3 个 LR 的平台上误报。

### 8.6 对照验证

把本阶段四处改动 stash 后重新构建，运行同一套测试：基线 38 项 PASS、0 FAIL、0 PANIC；恢复改动后 40 项 PASS、0 FAIL、0 PANIC。增量恰为新增的两个用例，无回归。

## 9. 局限与后续

1. **QEMU 与真实硬件的 LR 数量未对齐验证**。QEMU 报告 4 个 LR；AGX Orin 等目标平台的 `ICH_VTR_EL2` 尚未实测。代码已按 VTR 自适应，理论上硬件只有 3 个 LR 时会退回仅 LR1（此时饿死问题仍存在），因此在 Orin 上必须先确认 ListRegs 值。
2. **同优先级不可抢占**是设计使然，不是本阶段引入的问题。若真机上出现"队列长期不推进"，除槽位数量外还需检查优先级分配是否相同。
3. **本阶段不解决 Phase 203 的 PANIC 根因**。Phase 203 已排除三条主要写入路径（回卷快照换入、push/pop 写入、迁移 memcpy 搬运），本阶段发现的是消费侧的独立缺陷，两者没有观察到因果关联。
4. **维护中断（MI）未实现**。LR 全部占满时依赖下次世界切换的 `vgic_refill_pending()`，中间没有硬件 MI 驱动的补填。
5. **LR dump 在硬件不足 4 个 LR 时第 8 项恒为 0**。`vgic_get_lr3()` 选择返回 0 而不是尝试读取，因此观测者无法从该项区分「LR3 空」与「硬件无 LR3」。需要判别时读第 9 项（硬件 LR 数量）。