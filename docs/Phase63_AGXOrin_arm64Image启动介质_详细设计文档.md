# Phase 63：AGX Orin arm64 Image 启动介质

## 1. 目标

Phase 62 生成了链接到 `0x80080000` 的 Tegra raw image，但镜像起始位置直接是 aVisor 启动指令，没有标准 arm64 Linux Image header。U-Boot `booti` 和基于 extlinux 的启动流程通常依赖该头识别镜像布局。

Phase 63 为 Tegra 产物增加 64 字节 arm64 Image header、独立 `Image` 文件和构建期字段校验。QEMU 镜像保持原始入口布局不变。

本阶段支持的是 arm64 Image/`booti` 风格加载，不是可由 UEFI `LoadImage()` 直接执行的 PE/COFF EFI 应用。

## 2. Header 布局

Tegra `_start` 位于 `0x80080000`，前 64 字节布局为：

```text
0x00  跳转到真实入口的 AArch64 branch
0x04  保留字段
0x08  text_offset = 0x80000
0x10  image_size = image_payload_end - _start
0x18  flags = 0
0x20  res2 = 0
0x28  res3 = 0
0x30  res4 = 0
0x38  magic = 0x644d5241（内存字节为 ARMd）
0x3c  res5 = 0
```

第一条指令跳过完整 64 字节头，随后执行原有 EL 检查、DTB 参数保存和 MMU 初始化。

QEMU 构建未定义 `PLATFORM_TEGRA`，因此 `_start` 仍直接指向原始启动逻辑，不增加 header。

## 3. 镜像尺寸

链接脚本在已加载的代码、只读数据和初始化数据末尾定义：

```text
image_payload_end
```

header 中的 `image_size` 为：

```text
image_payload_end - _start
```

它描述文件有效载荷，不把运行时 BSS 和 128 页 Stage-1 table storage 计入磁盘镜像尺寸。运行时内存占用仍由 `image_end` 覆盖，DTB 内存规划会排除该范围。

## 4. 构建产物

执行：

```text
make -f Makefile.tegra clean
make -f Makefile.tegra verify-layout
```

生成：

```text
bin_tegra/Image
bin_tegra/kernel8.img
build_tegra/kernel8.elf
build_tegra/kernel8.list
```

`Image` 与 `kernel8.img` 内容相同。部署时应使用语义明确的 `bin_tegra/Image`，避免误选 QEMU 镜像。

## 5. 构建期校验

`verify-layout` 检查：

1. ELF `_start == 0x80080000`；
2. 文件至少包含完整 64 字节 header；
3. `text_offset == 0x80000`；
4. `image_size > 64`；
5. `image_size <= Image 文件大小`；
6. `flags == 0`；
7. `magic == 0x644d5241`。

任何字段不符都会使构建目标失败，不交付格式不完整的启动镜像。

验证输出：

```text
Tegra arm64 Image verified: entry=0x80080000 offset=0x80000 size=232788
```

镜像文件大小为 234024 字节。文件末尾可能包含由段对齐产生的 padding，因此 header `image_size` 小于等于文件大小是正常现象。

## 6. U-Boot 启动契约

预期启动方式为 `booti` 或内部最终调用 `booti` 的 extlinux 流程。加载器应：

1. 将 `Image` 加载到可用内存；
2. 加载 Tegra234 DTB；
3. 由 `booti <image_addr> - <dtb_addr>` 根据 Image header 完成布局处理；
4. 跳转时在 `x0` 传入 DTB 地址；
5. 以允许进入 EL2 的固件配置启动。

即使 header 声明 `text_offset=0x80000`，aVisor 最终仍要求运行地址为 `0x80080000`，因为当前镜像不是位置无关代码。启动加载器必须把入口安置到该链接地址。

## 7. 与 UEFI 的边界

标准 arm64 Image header 不等于 EFI application header。当前 `Image`：

- 可以作为 U-Boot `booti` 输入；
- 可能由 Jetson extlinux/U-Boot 兼容链加载；
- 不能作为 `BOOTAA64.EFI` 直接由 UEFI Boot Manager 执行；
- 不包含 PE/COFF header 或 EFI entry point；
- 不调用 EFI Boot Services。

如果目标设备只有原生 UEFI 启动且不提供 Linux Image 加载路径，后续需要增加 EFI stub/loader，而不是重命名当前文件。

## 8. 验证结果

### Tegra 静态验证

- 编译和链接成功；
- `_start = 0x80080000`；
- `ARMd` magic 位于 offset `0x38`；
- 首条 branch 跳过 64 字节 header；
- `Image` 与 `kernel8.img` 完全一致；
- IDE diagnostics 无错误。

### QEMU 回归

QEMU 干净构建及运行回归通过：

```text
[platform] stage1-map=dtb banks=1 tables=4
INFO[0]: GICv3 initialized.
[4.25] ITS initialized (GICv3 MSI controller)
[cpu1] GICv3 initialized
[vm1] virtio-net: ALL loopback tests PASSED!
[vm2] virtio-net: ALL loopback tests PASSED!
migration: source VM reclaimed (... done=1)
```

未发现 PANIC 或 ASSERT。

## 9. 下一阶段

下一阶段应根据实际 AGX Orin 启动环境二选一：

1. 若具备 U-Boot/extlinux：生成具体 extlinux stanza、加载地址和 DTB 路径，并进行串口首次启动；
2. 若只有 UEFI：实现最小 EFI loader 或 PE/COFF stub，由其加载 aVisor、获取 DTB/系统表并退出 Boot Services 后转入 EL2 入口。

在确认启动链类型前，不应声称当前 `Image` 可以直接从 Jetson UEFI 菜单执行。

## 10. Phase 64–65：extlinux 部署与 DTB 交付

Phase 64 在 `Makefile.tegra` 增加 `extlinux-package` 目标。Phase 65 进一步要求显式提供实际 DTB 文件，并对其 FDT magic 和 total size 做校验：

```sh
make -f Makefile.tegra extlinux-package \\
  TEGRA_DTB_SOURCE=/path/to/tegra234.dtb \\
  TEGRA_DTB_PATH=/boot/avisor/board.dtb
```

目标先运行 `verify-layout`，再生成：

```text
bin_tegra/deploy/boot/avisor/Image
bin_tegra/deploy/boot/avisor/board.dtb
bin_tegra/deploy/boot/extlinux/avisor.conf.fragment
```

配置片段仅包含 aVisor 的 `LABEL`、`LINUX` 和 `FDT` 项。应将其内容合并到现有 `extlinux.conf`，并保留原始 Jetson 启动项作为恢复入口。`TEGRA_DTB_PATH` 与 `TEGRA_IMAGE_PATH` 必须是目标系统中的绝对路径；`TEGRA_DTB_SOURCE` 必须指向存在且具有 `0xd00dfeed` magic 的 DTB 文件。

该目标是可审查的部署素材生成器，不会自动写入 SD/NVMe 分区，不会覆盖完整启动配置，也不证明当前固件实际支持 extlinux。DTB 文件名、分区挂载位置和 U-Boot 加载行为仍需在目标设备核实；没有 extlinux/U-Boot 启动路径的固件需要另行实现 EFI loader。

## 11. Phase 66：U-Boot 一次性启动脚本

`Makefile.tegra` 还提供 `uboot-package`，生成不修改环境变量的 U-Boot 命令脚本：

```sh
make -f Makefile.tegra uboot-package \\
  TEGRA_DTB_SOURCE=/path/to/tegra234.dtb \\
  TEGRA_UBOOT_INTERFACE=mmc \\
  TEGRA_UBOOT_DEVICE=0 \\
  TEGRA_UBOOT_PARTITION=1
```

默认生成：

```text
bin_tegra/deploy/boot/avisor/avisor-boot.cmd
```

内容等价于：

```text
fatload mmc 0:1 0x80000000 /boot/avisor/Image
fatload mmc 0:1 0x88000000 /boot/avisor/board.dtb
booti 0x80000000 - 0x88000000
```

该脚本只覆盖 `mmc`、`usb` 和 `nvme` 三类介质的命令模板；它不会自动执行 `saveenv`、不会写入启动分区，也不会替换恢复项。Image 加载地址 `0x80000000` 与 DTB 加载地址 `0x88000000` 是模板默认值，实际板卡必须确认没有覆盖固件、内核或其他保留内存。

## 12. Phase 67：U-Boot 加载地址安全校验

`uboot-package` 在生成命令前读取 arm64 Image header 中的 `text_offset` 和 `image_size`，计算实际占用区间：

```text
image_end = TEGRA_IMAGE_LOAD_ADDR + text_offset + image_size
```

构建期强制满足：

- `TEGRA_IMAGE_LOAD_ADDR == 0x80000000`，保证 `booti` 按 `text_offset=0x80000` 将入口放到链接地址 `0x80080000`；
- `TEGRA_DTB_LOAD_ADDR` 按 4KB 对齐；
- `TEGRA_DTB_LOAD_ADDR >= image_end`，避免 DTB 与 Image 加载、展开后的运行区间重叠。

不满足任一条件时，`uboot-package` 立即失败且不会生成新的启动脚本。该校验只覆盖 aVisor Image 与 DTB 之间的关系；目标板固件保留区、可信固件和其他动态分配仍需在实机启动前确认。

## 13. Phase 68：Tegra234 DTB 平台契约预检

新增 `tegra-dtb-check` 目标，对交付 DTB 执行 FDT header 边界检查，并要求 DTB 内容包含当前 CPU0 bring-up 所依赖的平台标记：

```sh
make -f Makefile.tegra tegra-dtb-check \\
  TEGRA_DTB_SOURCE=/path/to/tegra234.dtb
```

预检要求：

- FDT magic、版本、结构块和字符串块边界合法；
- 包含 `nvidia,tegra234`；
- 包含 `arm,gic-v3`；
- 包含 `arm,armv8-timer`；
- 包含 `nvidia,tegra194-hsuart`；
- 包含 PSCI 节点标记。

`extlinux-package` 和 `uboot-package` 都会自动依赖该预检。它只检查 DTB 的静态交付契约，不替代运行时对 `reg`、interrupt cells、GICR stride、PSCI method 和实际串口地址的解析；这些仍需使用真实 AGX Orin DTB 启动验证。

## 14. Phase 69：CPU0 bring-up DTB 审计日志

DTB 映射成功并启用 Tegra HSUART 后，bring-up-only 路径输出一组只读审计信息：

- CPU 数量；
- UART、GICD、GICR 基址和大小；
- GICR stride；
- hypervisor/virtual timer PPI；
- PSCI 方法；
- reserved-memory 数量；
- page-pool candidate 是否安全。

该日志不会启用 Guest、PCI、ITS、CPU1 或完整 scheduler 路径，也不会改变已有的 GIC/timer 门控。真实板卡首次启动时，应先保存这些审计行，再根据 `irq-config`、`runtime` 和 timer heartbeat 判断是否继续扩展硬件支持。

## 15. Phase 70：固件交接诊断

启动汇编现在记录 CPU0 进入入口时的异常级别，以及 DTB 参数来源：

```text
entry-el=2 source=x0
entry-el=3 source=x0
entry-el=2 source=x2
```

其中 `entry-el=3` 表示固件把 CPU0 交给 aVisor 时仍在 EL3，随后由入口代码降到 EL2；`entry-el=2` 表示直接从 EL2 进入。`source=x0` 是 AGX Orin 的正式 DTB 契约，`source=x2` 仅保留兼容诊断。DTB 无效时会显示 `source=none` 或 `fallback`，仍按现有平台安全路径处理，不会启用错误的 Tegra MMIO。

## 16. Phase 71：Tegra 交付前一键预检

新增：

```sh
make -f Makefile.tegra tegra-preflight \\
  TEGRA_DTB_SOURCE=/path/to/tegra234.dtb
```

该目标统一执行：

1. arm64 Image 入口和 header 校验；
2. Tegra234 DTB 静态契约校验；
3. Image/DTB U-Boot 加载地址冲突校验；
4. U-Boot `fatload`/`booti` 脚本生成和校验；
5. extlinux 配置片段生成和校验。

成功后输出 Image、DTB、入口地址和 U-Boot 介质摘要，并在 `bin_tegra/deploy` 下生成待审查素材。该目标不会复制到真实设备、修改 U-Boot 环境或覆盖恢复启动项。

## 17. Phase 72：部署清单与 SHA-256 校验

`tegra-preflight` 还生成：

```text
bin_tegra/deploy/boot/avisor/manifest.sha256
```

清单覆盖四个交付文件：

- `boot/avisor/Image`；
- `boot/avisor/board.dtb`；
- `boot/avisor/avisor-boot.cmd`；
- `boot/extlinux/avisor.conf.fragment`。

在部署目录中可执行：

```sh
cd bin_tegra/deploy
sha256sum -c boot/avisor/manifest.sha256
```

清单只用于交付审计，不是启动时安全验证，也不会自动复制到目标设备。

## 18. Phase 73：部署目录复核

新增：

```sh
make -f Makefile.tegra tegra-verify-deploy
```

该目标要求先存在 `manifest.sha256`，再检查四个清单条目、对应文件和全部 SHA-256 值。任何文件缺失、清单条目变化或内容被替换都会失败。它只读取 `bin_tegra/deploy`，不会访问真实设备，也不会修改部署目录。

## 19. Phase 74：自定义部署路径一致性

`TEGRA_IMAGE_PATH` 和 `TEGRA_DTB_PATH` 可以覆盖目标系统中的默认路径。Phase 74 让部署文件的相对路径、SHA-256 清单和 `tegra-verify-deploy` 使用同一组配置，不再硬编码默认路径；同时拒绝 Image、DTB、U-Boot 脚本或 extlinux 片段使用重复的部署路径。

## 20. Phase 75：部署路径遍历防护

新增 `tegra-path-check`，统一要求 Image 和 DTB 目标路径为绝对 POSIX 路径、互不相同且不包含 `..`。同时拒绝与生成的 U-Boot 脚本和 extlinux 片段路径冲突，避免自定义参数将文件写出 `bin_tegra/deploy` 或覆盖启动元数据。

## 21. Phase 76：U-Boot 参数预检

新增 `tegra-uboot-args-check`，统一校验：

- 介质类型只能是 `mmc`、`usb` 或 `nvme`；
- 设备号为非负十进制整数；
- 分区号为正十进制整数；
- Image 和 DTB 加载地址为正数且 4KB 对齐；
- Image 加载地址必须保持 `0x80000000`；
- DTB 加载地址不得早于 Image 加载地址。

该检查在 U-Boot 打包和 `tegra-preflight` 中自动执行，避免把非法参数直接写入 `fatload`/`booti` 脚本。

## 22. Phase 77：DTB 与运行时保留区隔离

arm64 Image header 的 `image_size` 只描述文件 payload，不包含加载后使用的 BSS 和 Stage-1 页表存储。Phase 77 从 Tegra ELF 读取 `image_end`，要求 `TEGRA_DTB_LOAD_ADDR >= image_end`，防止 DTB 虽未覆盖 Image 文件内容，却覆盖运行时 BSS 或 128 页页表区。预检同时输出文件 payload 结束地址、运行时保留区结束地址和 DTB 地址，便于实机审计。

## 23. Phase 78：DTB 完整加载区间校验

布局检查读取实际 DTB 文件长度，计算半开区间 `[TEGRA_DTB_LOAD_ADDR, dtb_end)`。除起始地址不得覆盖 `image_end` 外，还要求该区间非空且结束地址不超过 `2^48`，与当前 EL2 Stage-1 的 48-bit 地址契约保持一致。预检输出完整 DTB 区间，避免只审计起始地址而遗漏尾部溢出。

## 24. Phase 79：启动产物白名单审计

新增 `tegra-boot-artifacts-check`，对生成的 U-Boot 脚本和 extlinux 片段执行精确行匹配：

- U-Boot 脚本只能包含两条 `fatload` 和一条 `booti`；
- extlinux 片段只能包含 `LABEL`、`MENU LABEL`、`LINUX` 和 `FDT` 四行；
- 任何额外命令或配置行都会使 `tegra-preflight` 失败。

该审计用于防止部署产物被意外注入额外启动动作。

## 25. Phase 80：启动契约快照

`tegra-preflight` 新增 `boot/avisor/boot-contract.txt`，记录平台、入口、Image/DTB 加载地址和目标路径，以及 U-Boot 介质、设备和分区参数。契约文件使用固定键顺序，并纳入启动产物白名单和 `manifest.sha256`；`tegra-verify-deploy` 要求五个交付条目完整存在且哈希匹配。这样部署包可以独立说明自身的生成参数，契约被修改后也会被复核拒绝。

## 26. Phase 81：可复核部署归档

新增：

```sh
make -f Makefile.tegra tegra-package \
  TEGRA_DTB_SOURCE=/path/to/tegra234.dtb
make -f Makefile.tegra tegra-verify-package
```

`tegra-package` 先执行完整预检和部署目录复核，再生成 `bin_tegra/avisor-tegra234-deploy.tar`。归档使用固定文件顺序、所有者、时间戳和 ustar 格式，便于相同输入产生稳定交付物。

`tegra-verify-package` 不解包到文件系统，直接检查归档成员：

- 文件白名单必须由五个清单条目和 `manifest.sha256` 组成；
- 成员路径必须为相对路径且不得包含 `..`；
- 不允许符号链接、硬链接或其他特殊成员；
- 归档内五个交付文件必须通过清单中的 SHA-256 校验。

该归档只用于离线传输和复核，不会写入启动介质，也不会修改目标板的 U-Boot 或 extlinux 配置。

## 27. Phase 82：归档传输完整性

`tegra-package` 在 tar 归档旁生成：

```text
bin_tegra/avisor-tegra234-deploy.tar.sha256
```

旁路清单只允许一条小写 SHA-256 记录，文件名必须精确指向 `avisor-tegra234-deploy.tar`，不得包含目录。`tegra-verify-package` 在打开 tar 并检查成员之前先验证该记录和整个归档的 SHA-256；归档被截断、替换或传输损坏时会立即失败。通过整体校验后，仍继续执行 Phase 81 的成员白名单、路径类型和归档内清单复核。

该 SHA-256 文件用于发现传输错误和意外修改，不提供数字签名或来源认证。归档和旁路清单必须一起交付。

## 28. Phase 83：部署路径规范强化

`tegra-path-check` 进一步收紧 `TEGRA_IMAGE_PATH` 和 `TEGRA_DTB_PATH`：

- 必须是规范化的绝对 POSIX 路径，不能含有 `.`、`..`、重复斜杠或尾部斜杠；
- 必须包含实际文件名，不能只是目录；
- 只能使用可安全写入 U-Boot/extlinux 配置的 ASCII 路径字符；
- 不能覆盖 `avisor-boot.cmd`、`boot-contract.txt`、`manifest.sha256` 或 extlinux 片段。

这样自定义 Image/DTB 路径不会覆盖生成的部署元数据，也不会把空格、控制字符或 shell 特殊字符注入启动产物。

## 29. Phase 84：构建参数注入防护

Tegra 构建入口统一登记 DTB 来源、目标路径、U-Boot 介质/设备/分区和加载地址参数，并在 GNU Make 解析阶段拒绝参数中的美元展开。参数校验器通过环境变量读取原始值，不再把未经验证的输入直接拼入 Python 命令文本。

新增 `tegra-dtb-source-check`，要求 `TEGRA_DTB_SOURCE`：

- 是存在的普通文件；
- 使用规范化绝对路径；
- 只包含安全 ASCII 路径字符。

U-Boot 参数校验同样改为读取环境变量，并要求加载地址使用显式 `0x` 十六进制格式。`tegra-boot-contract` 在写入任何参数前依赖全部路径、DTB 来源和 U-Boot 参数检查，防止恶意或格式错误的 Make 命令行参数进入 shell、启动脚本和契约文件。

## 30. Phase 85：DTB 来源可追溯性

`tegra-dtb-source-check` 现在拒绝符号链接形式的 DTB 来源，只接受规范绝对路径指向的普通文件。启动契约新增唯一一条：

```text
dtb-source-sha256=<64 位小写 SHA-256>
```

该摘要由源 DTB 内容计算，并在启动产物审计中按固定契约字段复核。预检生成部署清单前还会比较源 DTB 与部署目录中的 DTB 内容摘要，确保复制过程没有改变实际启动的 DTB。归档复核同样要求契约中的 DTB 来源摘要存在且格式正确。

该机制提供 DTB 内容追踪和部署一致性检查，但不提供数字签名、来源认证或防篡改保证。

## 31. Phase 86：部署清单严格复核

`tegra-verify-deploy` 现在对 `manifest.sha256` 执行严格解析，而不再只检查文件名集合：

- 必须恰好包含五个交付文件，每个文件只能出现一次；
- 摘要必须是 64 位小写 SHA-256，路径必须是安全的相对 POSIX 路径；
- 禁止绝对路径、`..` 路径组件和未登记文件；
- 逐项重新计算部署目录文件摘要，并与清单记录比较。

因此部署目录在生成归档前就会完成独立的格式、路径、文件存在性和内容完整性复核。

## 32. Phase 87：归档清单严格复核

`tegra-verify-package` 对归档内 `manifest.sha256` 使用与部署目录相同的严格规则：条目数量必须精确对应归档中的五个负载文件，摘要格式必须为 64 位小写 SHA-256，路径只能是安全相对路径且不得重复。验证器拒绝缺失、重复、额外或格式错误的清单条目，并逐个核对归档成员内容摘要。启动契约中的 DTB SHA-256 也要求完全匹配字段格式，而不只是检查长度。

## 33. Phase 88：归档元数据契约

部署归档现在固定六个普通文件的成员顺序和权限：Image 为 `0755`，其余文件为 `0644`。归档验证器要求成员名称按约定顺序唯一出现，禁止目录及其他成员类型，并复核 UID/GID 为 0、时间戳为 Unix epoch、权限与文件角色一致。由此，外部摘要即使被重新生成，成员重复、顺序变化或元数据篡改仍会被内部契约拒绝。

## 34. Phase 89：归档身份元数据纯净性

归档验证进一步要求每个 USTAR 成员的用户名和组名为空、设备号为零且不存在 PAX 扩展字段。这样可以避免依赖打包环境的身份文本、设备元数据或扩展属性，确保归档内容只由约定的文件路径、字节内容和固定元数据决定。

## 35. Phase 90：归档字节封装契约

`tegra-verify-package` 现在直接检查归档原始字节：总长度必须对齐 GNU tar 的 10 KiB 记录边界，每个成员头必须包含规范 USTAR magic/version，最后一个负载块后必须是包含双零结束块的全零填充，且归档长度必须是该逻辑结束位置对应的最小记录长度。该检查拒绝在合法成员之后拼接非零数据、额外记录或非 USTAR 头，即使攻击者同步更新了外部 SHA-256。

## 36. Phase 91：归档路径编码规范

归档验证器现在同时检查 USTAR 原始路径字段：成员名称必须使用 ASCII 编码，`name` 字段内容后只能是零填充，`prefix` 字段必须全部为零。当前部署路径均为 100 字节以内的 ASCII 短路径，因此不允许通过 prefix 拼接、非 ASCII 编码或路径字段尾随字节表达同一或伪造成员名。

## 37. Phase 92：归档成员头字段规范

归档验证继续固定 USTAR 成员头的数值表示：权限、大小使用零终止的八进制字段，UID/GID 和 mtime 使用全零字段，typeflag 必须为普通文件 `0`，linkname 和 dev 字段必须为空零填充，并重新计算头部 checksum。这样可以拒绝数值相同但字节表示不同的成员头。

## 38. Phase 93：归档数据块边界契约

归档验证器现在要求成员头从偏移 0 开始、每个数据区从头部后的 512 字节边界开始，成员按数据块连续排列，且每个文件有效内容后的块内填充必须全部为零。成员结束后仍要求固定的双零结束块和 10 KiB 记录填充，从而拒绝数据区隐藏字节、间隙或非规范边界。

## 39. Phase 94：USTAR 保留字段纯净性

归档成员头继续要求 `uname`、`gname` 为空零填充，设备主次编号字段采用规范的零终止八进制表示，扩展保留区域全部为零。头部字段复核因此覆盖完整的 USTAR 固定头布局，任何未登记的身份、设备或保留字节变化都会导致归档验证失败。

## 40. Phase 95：USTAR 数值字段编码规范

归档验证器进一步要求 mode、UID、GID、size、mtime、checksum 和设备编号字段使用 ASCII 八进制数字，并以规范终止字节结束；checksum 字段的空格位置单独固定。随后再按字段语义和头部原始字节重新计算 checksum，拒绝非八进制字符、错误终止符或等价但非规范的数值编码。

## 41. Phase 96：归档 DTB 摘要绑定

归档复核现在不仅检查启动契约中的 `dtb-source-sha256` 格式，还重新计算归档内 `board.dtb` 的 SHA-256，并要求其与契约字段完全一致。这样可以确认归档实际携带的 DTB 与契约声明绑定；该机制仍不替代数字签名或来源认证。

## 42. Phase 97：归档启动契约完整绑定

归档验证器现在要求启动契约恰好包含 11 个固定顺序字段，并将平台、入口、加载地址、部署路径和 U-Boot 参数与当前验证参数逐项比较，同时继续将最后的 DTB 摘要绑定到归档内 DTB。额外、缺失、重复、重排或语义不一致的契约字段都会导致验证失败。

## 43. Phase 98：归档启动脚本语义绑定

归档验证器现在逐行复核 `avisor-boot.cmd` 和 extlinux 片段，要求 U-Boot 接口、设备、分区、镜像和 DTB 加载地址及部署路径与当前验证参数完全一致。即使攻击者同步修改归档 manifest 和外层摘要，改变实际启动命令或 extlinux 入口仍会被拒绝。
