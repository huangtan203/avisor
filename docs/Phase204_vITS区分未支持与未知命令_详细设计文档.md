# aVisor Phase 204 详细设计：vITS 区分「合法未支持」与「非法未知」命令

> 平台：QEMU virt / AArch64 EL2 / GICv3 ITS + vITS
> 前置阶段：Phase 144 未知命令 fail-stop，Phase 150 软件错误状态寄存器
> 本阶段目标：把「规范合法但本实现未实现」的 opcode 与「真正非法」的 opcode 分开上报，前者报 `VITS_ERR_UNSUPPORTED`，后者仍报 `VITS_ERR_UNKNOWN_OPCODE`。

## 1. 背景

Phase 144 之后，所有未在 `vits_process_one()` 中实现分支的 opcode 都走同一条 `default` 路径，按 `VITS_ERR_UNKNOWN_OPCODE` 上报并 fail-stop。

这条路径把两类完全不同的情况混为一谈：

- **实现缺口**：opcode 是 GICv3 ITS 规范定义的合法命令（如 `MOVI`、`INVALL`、`MOVALL`），Guest 驱动按规范发出，只是 aVisor 尚未实现；
- **Guest 违规**：opcode 不属于任何规范命令（如测试中的 `0x7F`），属于 Guest 的非法行为。

两者都 stop 队列是对的，但原因码相同会让排障时分不清「要不要补实现」还是「Guest 出了问题」。Phase 204 只解决上报区分，不实现新命令。

### 1.1 关于本阶段的实施路径

本阶段最初设想为「补全 vITS 命令集」，后收窄为「只做上报区分」。收窄原因：实现 MOVI/INVALL/MOVALL 等命令需要对应的物理 ITS 操作与 LPI 影子映射改动，属于独立工作量；而上报区分可以独立交付且不改变 fail-stop 语义。

实施时进一步分为两步提交：

1. 先建分派结构（判定函数恒返回 0，行为与改动前完全等价）；
2. 核对 opcode 数值后登记并放开判定，同时补测试。

## 2. 目标与非目标

目标：

- `default` 分支先判定 opcode 是否为「规范合法但未实现」；
- 合法未实现 → `VITS_ERR_UNSUPPORTED`；非法 → `VITS_ERR_UNKNOWN_OPCODE`；
- 登记本实现未覆盖的 GICv3 opcode 数值；
- Guest 回归逐条覆盖新增 opcode，校验 CREADR 停留、原因码、失败槽位号与队列复位；
- 原有 `0x7F` 未知 opcode 用例行为不变。

非目标：实现 MOVI/INT/CLEAR/MAPI/INV/INVALL/MOVALL 的命令语义；改动已知 5 条命令的处理；登记 GICv4（`0x2x`）命令。

## 3. opcode 数值来源与核对

opcode 数值取自本机 Linux 内核头文件 `include/linux/irqchip/arm-gic-v3.h`，两个版本 `5.15.0-198` 与 `6.8.0-138` 的定义完全一致：

| opcode | 命令 | aVisor 状态 | 本阶段处理 |
|---|---|---|---|
| `0x01` | MOVI | 未实现 | 判定为 UNSUPPORTED |
| `0x03` | INT | 未实现 | 判定为 UNSUPPORTED |
| `0x04` | CLEAR | 未实现 | 判定为 UNSUPPORTED |
| `0x05` | SYNC | 已实现 | 不变 |
| `0x08` | MAPD | 已实现 | 不变 |
| `0x09` | MAPC | 已实现 | 不变 |
| `0x0A` | MAPTI | 已实现 | 不变 |
| `0x0B` | MAPI | 未实现 | 判定为 UNSUPPORTED |
| `0x0C` | INV | 未实现 | 判定为 UNSUPPORTED |
| `0x0D` | INVALL | 未实现 | 判定为 UNSUPPORTED |
| `0x0E` | MOVALL | 未实现 | 判定为 UNSUPPORTED |
| `0x0F` | DISCARD | 已实现 | 不变 |

### 3.1 GICv4 命令不登记

GICv4 命令为 `0x2x`（`| 0x20`）：VMOVI `0x21`、VMOVP `0x22`、VSGI `0x23`、VSYNC `0x25`、VMAPP `0x29`、VMAPTI `0x2A`、VINVALL `0x2D`、INVDB `0x2E`。

`vits_mmio_read()` 返回的 `TYPER = 0x00A10E11`，其 bit1（VLPIS）为 0，即不向 Guest 宣称虚拟 LPI 支持。Guest 不应发出 GICv4 命令，因此不纳入「合法未支持」集合，仍按 UNKNOWN 处理。

### 3.2 命名更正

早前对 vITS 缺口的描述中出现过 `INTERRUPT`、`UPDATE` 两个命令名，规范中不存在。正确名称是 `INT`（`0x03`）与 `CLEAR`（`0x04`）；`UPDATE` 无对应命令。以第 3 节表格为准。

## 4. 详细设计

### 4.1 新增判定函数

`vits_opcode_legal_but_unsupported()` 对第 3 节的 7 条未实现 opcode 返回 1，其余返回 0。它以 switch 列举，不使用区间判断，避免未来新增 opcode 时被误纳入。

第一步提交时该函数恒返回 0，注释说明「各命令码需按规范原文核对，未经核对不写入」，因此 `default` 分支行为与 Phase 144 完全等价。第二步提交核对数值后放开判定。

### 4.2 default 分支拆分

先判合法未支持，再落到非法路径：

```c
if (vits_opcode_legal_but_unsupported(opcode)) {
    if (!vits->halted || vits->halted_at != offset)
        WARN("vITS: unsupported command opcode 0x%02x at offset 0x%lx", ...);
    vits->halt_reason = VITS_ERR_UNSUPPORTED;
    return -1;
}
if (!vits->halted || vits->halted_at != offset)
    WARN("vITS: unknown command opcode 0x%02x at offset 0x%lx", ...);
vits->halt_reason = VITS_ERR_UNKNOWN_OPCODE;
return -1;
```

两条路径都返回 -1，复用 Phase 143 的失败出口，`vits_process_cmdq()` 无需修改。WARN 去重条件沿用 Phase 147，同一停止点重复访问不再重复告警。

## 5. 架构

```mermaid
flowchart TD
    C[命令槽位 cr] --> D{opcode}
    D -->|SYNC/MAPC/MAPD/MAPTI/DISCARD| K[既有处理]
    D -->|MOVI/INT/CLEAR/MAPI/INV/INVALL/MOVALL| S[WARN unsupported, reason=3, -1]
    D -->|其它| U[WARN unknown, reason=1, -1]
    S --> H[vits_process_cmdq: creadr=cr, 停止]
    U --> H
```

两条失败路径汇入同一停止出口，区别仅在 `halt_reason` 与 WARN 文本。

## 6. 不变量

| 不变量 | 保证方式 |
|---|---|
| fail-stop 语义不变 | 两条路径都返回 -1 |
| 已知 5 条命令行为不变 | 判定仅作用于 default 分支 |
| `0x7F` 仍报 UNKNOWN | 不在判定函数的 case 列表内 |
| GICv4 不被当作合法未支持 | 判定函数不含 `0x2x` |
| 错误状态槽位号正确 | 沿用 `halted_at / VITS_CMD_SIZE`（32） |

## 7. 错误处理

- 合法未实现：停止，`halt_reason = VITS_ERR_UNSUPPORTED`（3），CREADR 保留在槽位；
- 非法：停止，`halt_reason = VITS_ERR_UNKNOWN_OPCODE`（1），CREADR 保留在槽位；
- 恢复：两路一致，仅通过 `CTLR=0 → 重写 CBASER → CTLR=1` 复位。

`VITS_ERR_STATUS`（`0x0200`）：`bit0` 为 halted，`[15:8]` 为原因码，`[31:16]` 为失败槽位号（`halted_at / 32`）。

## 8. 验证

### 8.1 构建

`make -B -f Makefile.virt -j2`：`build=0`，0 个 error。`vits.c` 无新增 warning；`main.c` 新增代码行（5696–5743）无 warning。日志中其余 `main.c` warning 为既有告警。

### 8.2 Guest 回归

`vits_test()` 末尾新增逐条测试：对 7 条 opcode 各构造一个槽位，提交后断言：

1. `CREADR` 停在该槽位（未被消费）；
2. `VITS_ERR_STATUS` 的 halted 位为 1；
3. 原因码为 `VITS_ERR_UNSUPPORTED`；
4. 槽位号为 `op_slot / 32`；
5. 经 `CTLR=0 → CBASER 重写 → CTLR=1` 后 `CREADR` 与 `CWRITER` 均为 0。

全部通过时输出 `vITS: 7 unsupported GICv3 opcodes halted with UNSUPPORTED`。

### 8.3 QEMU 单轮

35 秒 timeout，退出码 124（测试窗口结束）。结果：

- `PANIC` 0，`FAIL` 0；
- 出现 `vITS: 7 unsupported GICv3 opcodes halted with UNSUPPORTED`；
- 无 `vITS: FAILED`；
- 原有 `vITS: unknown opcode halted queue, CREADR retained` 仍出现，证明 `0x7F` 行为不变。

### 8.4 未验证

- 仅单轮回归。新用例不依赖时序，但整体稳定性未做多轮统计。
- `INT`/`CLEAR` 归入「合法未支持」是依规范命令表与实施决策确定的；二者语义与虚拟 LPI 相关，其在本实现的正确归属未独立验证。

## 9. 限制

- 只区分上报，不实现命令。Guest 若真正依赖 MOVI/INVALL 等命令，仍会在首次出现处停队列；
- 命令失败后只报串口 WARN 与软件错误状态寄存器，真实硬件另有 ITS 错误记录；
- GICv4 命令保持 UNKNOWN；若将来置位 TYPER.VLPIS，需要重新评估其归属。

## 10. 文件映射

| 文件 | 职责 |
|---|---|
| `include/boards/virt/vits.h` | 登记 12 条 GICv3 opcode |
| `hypervisor/boards/virt/vits.c` | 判定函数与 default 分支拆分 |
| `guests/el1_test/main.c` | 7 条 opcode 的 UNSUPPORTED 逐条回归 |
| 本文件 | opcode 来源、语义、不变量与验证边界 |

## 11. 总结

Phase 204 把 vITS 命令失败分成「实现缺口」与「Guest 违规」两类上报，使用户与后续开发能凭 `VITS_ERR_STATUS` 的原因码直接判断问题性质。fail-stop 语义、已知命令处理与 `0x7F` 未知用例均未改变。改动限于一个判定函数、`default` 分支拆分和一段 guest 回归。
