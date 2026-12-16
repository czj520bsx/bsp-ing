<<<<<<< HEAD
# kernel

> 相关：[[启动链]] · [[uboot]] · [[rootfs]] · [[README]]

## 0. 定位与源码地图

内核的职责：从 U-Boot 跳转后接管 CPU，建立虚拟内存、中断、调度、驱动模型等基础设施；按 initcall 初始化设备驱动，挂载 rootfs，最后 exec 用户态 `init`（进入 [[rootfs]]）。

### 版本与配置锚点

- 本文源码：**Linux 5.10.198（Rockchip RK3562 定制）**，SDK 目录 `kernel-5.10/`（`kernel` 软链指向它）
- 当前板级配置：`device/rockchip/rk3562/hzhy_rk3562_sp_defconfig`
  - `RK_KERNEL_CFG="hzhy_rk3562_sp_defconfig"`
  - `RK_KERNEL_DTS_NAME="hzhy_rk3562_sp"`
  - `RK_USE_FIT_IMG=y`
- 板级 DTS 位置：`kernel-5.10/arch/arm64/boot/dts/rockchip/hzhy_rk3562_sp.dts`（及同目录 `.dtsi`）
- 注意：K7 RK3576 若使用 6.1 内核，**启动流程和核心概念相通，但文件路径、函数名、设备树细节要以实际 SDK 源码为准**，不要把 5.10 细节硬套过去。

### 源码文件地图

| 文件/目录 | 职责 |
|-----------|------|
| `arch/arm64/kernel/head.S` | ARM64 启动汇编入口：`primary_entry`、创建初始页表、开 MMU、`__primary_switched`、跳 `start_kernel` |
| `arch/arm64/kernel/setup.c` | `setup_arch()`：解析 FDT/bootargs、memblock、SMP/PSCI 等 Arch 级初始化 |
| `init/main.c` | `start_kernel()`、`rest_init()`、`kernel_init()`、`do_basic_setup()`、`do_initcalls()` |
| `init/do_mounts.c` | `prepare_namespace()`、`mount_root()` 等 rootfs 挂载逻辑 |
| `drivers/of/fdt.c`、`drivers/of/base.c`、`drivers/of/platform.c` | FDT 展开为 `device_node` 树，`of_platform_populate` 创建 `platform_device` |
| `drivers/base/core.c`、`drivers/base/dd.c`、`drivers/base/platform.c` | 设备/驱动/总线模型，platform 总线，`really_probe()`、probe defer |
| `kernel/irq/*`、`drivers/irqchip/*` | 中断 core、flow handler、GIC/irq_domain |
| `drivers/clk/rockchip/`、`drivers/pinctrl/`、`drivers/gpio/`、`drivers/regulator/` | 时钟、pinmux、GPIO、电源等设备资源框架 |
| `kernel/dma/`、`mm/cma.c`、`drivers/iommu/` | DMA 映射、CMA、IOMMU 基础 |

---

## 1. 启动全貌

### 1.1 一张总图

```text
U-Boot boot_jump_linux
  → 跳 kernel entry：EL1，MMU off，D-cache off，x0 = DTB 物理地址
  → head.S primary_entry
       preserve_boot_args                 // 保存 x0 等启动参数
       init_kernel_el                     // 进入合适 EL（内核通常 EL1）
       建初始页表 / __cpu_setup
       __enable_mmu                       // 打开 MMU
       __primary_switched
         设栈、VBAR、FDT 交给 C 全局变量、清 BSS、early FDT 映射
         → b start_kernel
  → start_kernel（init/main.c）
       local_irq_disable / boot_cpu_init
       setup_arch(&command_line)          // FDT、bootargs、memblock、页表、SMP/PSCI
       setup_command_line / parse_early_param
       mm_init / sched_init / init_IRQ / time_init
       local_irq_enable
       console_init                       // printk 控制台可用
       各种子系统初始化...
       arch_call_rest_init()              // → rest_init()
  → rest_init
       kernel_thread(kernel_init, ...)    // pid 1 候选
       kernel_thread(kthreadd, ...)       // 内核线程管理
       complete(kthreadd_done)
       当前线程 → idle（不再回到 start_kernel）
  → kernel_init → kernel_init_freeable
       wait_for_completion(kthreadd_done)
       smp_init / sched_init_smp
       do_basic_setup                     // driver_init → do_initcalls()
       console_on_rootfs
       prepare_namespace → mount_root     // 若未走 ramdisk/initramfs
  → kernel_init
       free_initmem()
       system_state = SYSTEM_RUNNING
       依次尝试 run_init_process：
         ramdisk init → init= → CONFIG_DEFAULT_INIT → /sbin/init → /etc/init → /bin/init → /bin/sh
       成功 → 用户态 init（见 [[rootfs]]）
```

### 1.2 关键检查点

| 检查点 | 关键动作 | 得到什么 |
|--------|----------|----------|
| 汇编入口 `head.S` | 保存启动参数、切 EL1、建初始页表、开 MMU、设栈/VBAR/清 BSS | 可以执行 C 代码的早期内核环境 |
| `start_kernel` 前半 | `setup_arch`、命令行解析、`mm_init`、`sched_init`、`init_IRQ`、`time_init` | 内存管理、调度、中断、时间基础 |
| `start_kernel` 后半 | `local_irq_enable`、`console_init`、各子系统初始化、`rest_init` | 控制台可用；系统开始有 idle/kernel_init/kthreadd 分工 |
| `kernel_init_freeable` | `smp_init`、`do_basic_setup`（`driver_init` + `do_initcalls`）、`prepare_namespace` | 多核、设备模型、驱动初始化、rootfs 挂载 |
| `kernel_init` 尾部 | `free_initmem`、`system_state = RUNNING`、`run_init_process` | 释放 `__init` 段，exec 用户态 `init` |

### 1.3 几个容易混淆的概念

- **x0 传 DTB**：U-Boot 跳内核时，`x0` 通常放的是设备树（FDT）物理地址；内核早期保存它，后面 `setup_arch` 用来解析内存、CPU、`/chosen/bootargs` 等。
- **`console_init` 之前的打印**：早期启动阶段靠 `earlycon`/`earlyprintk` 等机制输出，完整 `printk` 控制台是在 `console_init` 之后才可用。
- **`setup_arch` 主要做什么**：读 FDT（包括 `/chosen/bootargs`）、识别内存（memblock）、展开设备树所需信息、摸清 CPU/电源与 PSCI/SMP 管理方式。
- **`start_kernel` 不是一直跑下去**：它最后通过 `rest_init` 创建 `kernel_init` 和 `kthreadd`，当前上下文转成 idle；真正把系统带进用户态的是 `kernel_init`。

---

## 2. 驱动模型主线：DTS → platform_device → probe

### 2.1 initcall 级别与执行顺序

`do_basic_setup()` 里先 `driver_init()` 让设备/总线/class 模型基础就绪，再 `do_initcalls()` 按固定级别逐个执行启动时登记的函数：

```text
early → pure(0) → core(1) → postcore(2) → arch(3) → subsys(4) → fs(5) → device(6) → late(7)
```

常见对应关系（记住“级别决定大致先后”，不必死背宏名）：

| 宏/写法 | 级别 | 典型用途 |
|---------|------|----------|
| `early_initcall()` | early | 极早期初始化 |
| `pure_initcall()` / `core_initcall()` | pure/core | 核心基础设施 |
| `postcore_initcall()` | postcore | 核心之后 |
| `arch_initcall()` | arch | 架构/平台相关，如 DT populate |
| `subsys_initcall()` | subsys | 子系统框架 |
| `fs_initcall()` | fs | 文件系统 |
| `device_initcall()` / 常见 `module_init()`（内建时） | device | 大多数设备驱动 |
| `late_initcall()` | late | 较晚的补充初始化 |

> 驱动能不能 probe 到设备，不只看 `probe()` 函数本身，还受 **device 创建时机、driver 注册级别、依赖资源是否 ready** 影响。

### 2.2 DTS 是怎么变成设备并触发 probe 的

```text
启动早期（head.S/setup_arch）
  .dtb ──unflatten──► device_node 树（只是描述数据，还没有操作硬件）
        ↓
do_initcalls ① arch 级（如 of_platform_default_populate_init → of_platform_populate）
  遍历 status != "disabled" 的节点
  ──创建──► platform_device 挂到 platform 总线
            （此时只是“设备对象”，还没 probe）
        ↓
do_initcalls ② device 级（常见驱动 xxx_init → platform_driver_register）
  总线按 compatible / of_match_table 匹配设备与驱动
  命中 → really_probe() → drv->probe(dev)
          这时才 ioremap / 拿时钟/复位/供电/GPIO / 申请中断 / 注册字符设备或子系统设备
```

一句话：**① 造出设备对象；② 决定谁来操作这类硬件并 probe。** 先后顺序靠 initcall 级别保证。

### 2.3 匹配、probe 与 probe defer

- 匹配钥匙是 DTS 的 `compatible` 与驱动的 `of_device_id[]` / `of_match_table`。
- `probe(dev)` 里常见工作：拿资源 → 初始化硬件 → 注册到子系统（字符设备、input、V4L2、DRM、ASoC 等）。
- **`-EPROBE_DEFER`**：依赖的资源/驱动还没 ready（如 clock、reset、regulator、pinctrl、上游总线驱动），驱动返回这个错误后，设备会被放入 deferred probe 列表，等后续 probe 成功后再重试；排查可看内核日志里 deferred probe pending、debugfs 的 `devices_deferred`（若启用）。
- **`devm_*`**：资源托管在 `device` 上，probe 失败或解绑时自动释放；常用 `devm_ioremap_resource`、`devm_clk_get`、`devm_reset_control_get`、`devm_gpiod_get`、`devm_request_irq` 等。注意 devm 不是万能的，手动申请/释放顺序要清楚。

### 2.4 DTS 属性 ↔ 驱动资源获取对照

| DTS 属性 | 驱动里常见获取方式 |
|----------|--------------------|
| `reg` / `reg-names` | `platform_get_resource()`、`devm_platform_ioremap_resource()` |
| `interrupts` | `platform_get_irq()`、`of_irq_get()` |
| `clocks` / `clock-names` | `devm_clk_get()`、`devm_clk_get_optional()` |
| `resets` / `reset-names` | `devm_reset_control_get()` |
| `pinctrl-0` 等 | pinctrl/core 自动绑定；必要时 `devm_pinctrl_get()` |
| `gpios` / `gpio` | `devm_gpiod_get()` / `devm_gpiod_get_optional()` |
| `*-supply` | `devm_regulator_get()` |
| `dmas` / `dma-names` | `dma_request_chan()` 等 |

---

## 3. 设备资源与中断基础

### 3.1 资源生命周期

- 地址资源：`ioremap`/`devm_platform_ioremap_resource` 把寄存器物理地址映射成内核虚拟地址。
- 时钟/复位：`clk_prepare_enable` / `clk_disable_unprepare`、`reset_control_assert/deassert`；probe 失败路径要保证解绑后不会把共享资源关坏。
- 电源：regulator 由 `devm_regulator_get` 获取，注意使能/关闭和电压约束。
- pinctrl/GPIO：pinctrl 负责 pinmux/电气属性，GPIO descriptor 接口 `gpiod_*` 拿引脚。
- `devm` 资源在 driver unbind / probe 失败时自动回滚；手动资源要按申请逆序释放。

### 3.2 中断主线

```text
DTS 的 interrupt-parent / interrupts
  → irq_domain 解析映射成 virq
  → request_threaded_irq() / devm_request_irq() 注册 irqaction
  → 外设触发中断
  → GIC 分发到 CPU
  → 通用 IRQ flow handler → 驱动 handler
       ├─ primary handler：硬中断上下文，快进快出
       └─ threaded handler：可睡眠的线程上下文（threaded IRQ）
```

要点：

- 硬中断上下文**不能睡眠**（不能用 mutex、不能做入睡等待），需要 `spin_lock_irqsave`、原子操作、`waitqueue`/`completion` 通知进程等。
- 线程化中断（`request_threaded_irq`）把耗时/可能睡眠的处理放到内核线程里，硬中断只做快速确认或唤醒。
- handler 返回值常见 `IRQ_HANDLED`、`IRQ_NONE`、`IRQ_WAKE_THREAD`；共享中断要正确判断是否本设备触发。
- 查中断：`/proc/interrupts`、`/proc/irq/`、`dmesg`。

### 3.3 DMA / CMA / IOMMU（了解）

- `dma_alloc_coherent()`：分配设备可直接用的 coherent DMA buffer；streaming DMA 用 `dma_map_single()`/`dma_unmap_single()` 等。
- **CMA**：为多媒体等需要大块连续物理内存的设备预留连续区域；DTS 里通过 `reserved-memory` 等配置，`mm/cma.c` 管理。
- **IOMMU**：给设备提供 IOVA 映射，允许非连续物理页拼成设备看到的一段连续地址，并做隔离；没有 IOMMU 时，很多外设需要物理连续内存。
- 这部分是后续理解 V4L2/DRM 摄像头链路的铺垫，先掌握“为什么需要、怎么配置、怎么从驱动里拿”即可。

---

## 4. 挂载 rootfs 与启动 init

### 4.1 内核命令行参数

- `root=`：根设备名/UUID/PARTUUID，`root_dev_setup()` 保存到 `saved_root_name`
- `rootwait`：根设备尚未出现时一直等，常用于 eMMC/SD 驱动异步 probe
- `rootfstype=`：文件系统类型（如 ext4、squashfs）
- `rootdelay=`：挂载前延迟等待
- `init=`：指定用户态 init 路径
- `rdinit=`：指定 initramfs/ramdisk 里的 init 路径

### 4.2 `prepare_namespace` 与 `mount_root`

```text
prepare_namespace()
  ├─ root_delay 等待
  ├─ wait_for_device_probe()           // 等 eMMC 等设备 probe 完成
  ├─ saved_root_name → ROOT_DEV        // 解析 root= 名字/UUID
  ├─ initrd_load()                     // 是否有 initrd/ramdisk
  ├─ rootwait 循环等待设备出现
  ├─ mount_root()                      // 创建 /dev/root，mount_block_root()
  └─ devtmpfs_mount → MS_MOVE → chroot("/")
```

### 4.3 `kernel_init` 怎么找 init

大致顺序：`ramdisk_execute_command`（`rdinit=`）→ `execute_command`（`init=`）→ `CONFIG_DEFAULT_INIT` → `/sbin/init` → `/etc/init` → `/bin/init` → `/bin/sh`；全部失败就 `panic("No working init found...")`。

Buildroot/BusyBox 环境通常落到 `/sbin/init`，成功串口可见：

```text
Run /sbin/init as init process
```

之后进入 [[rootfs]] 的 BusyBox `init_main`。

### 4.4 常见挂载失败

| 现象 | 常见原因 | 下一步 |
|------|----------|--------|
| `VFS: Cannot open root device` | UUID/分区名错、DTB 里分区信息不对、root= 拼错 | 对板子上 `cat /proc/cmdline`、分区表、`ls -l /dev/disk/by-*` 或 `blkid` |
| `Waiting for root device` | 缺 `rootwait`，或 eMMC 驱动/存储控制器 probe 没起、供电/时钟有问题 | 看前面是否有 MMC 驱动 probe 报错；确认驱动/DT 配置和硬件 |
| `Kernel panic - not syncing: VFS` | 镜像坏、rootfstype 不匹配、分区未烧录 | 检查镜像/格式/分区和烧录结果 |
| `No working init found` | rootfs 里没有可用 `/sbin/init`、路径/权限错、动态库缺失、架构不对 | 转 [[rootfs]] 检查 init、解释器/动态库、可执行权限 |

---

## 5. RK3562 构建/调试与失败路径

### 5.1 SDK 构建入口

```text
device/rockchip/rk3562/hzhy_rk3562_sp_defconfig
  RK_KERNEL_CFG="hzhy_rk3562_sp_defconfig"
  RK_KERNEL_DTS_NAME="hzhy_rk3562_sp"
  RK_USE_FIT_IMG=y
        ↓
SDK build.sh / kernel 构建脚本
  → kernel-5.10/arch/arm64/configs/hzhy_rk3562_sp_defconfig
  → kernel-5.10/arch/arm64/boot/dts/rockchip/hzhy_rk3562_sp.dts（+ dtsi）
  → 编译 kernel Image/dtb，并按配置参与 boot.img / FIT 打包
```

> 当前 SDK 里 `kernel` 软链指向 `kernel-5.10`，版本为 **5.10.198**；改动 kernel 配置/设备树后，走 SDK 构建流程重新打包并烧录验证。

### 5.2 常用调试手段

- 串口/启动参数：`earlycon`、`loglevel=`、`console=`、`root=`、`rootwait`
- 内核日志：`dmesg`、`console_init` 前后日志分界、`loglevel=8` 看 detail
- initcall 调试：`initcall_debug`（可看每个 initcall 耗时/返回值）
- 设备树：`/proc/device-tree/`、`/sys/firmware/devicetree/base/`、`fdtdump`/反编译 dtb 对照 DTS
- probe/defer：`devices_deferred`（debugfs）、驱动日志、`/sys/bus/platform/devices/`、`/sys/bus/platform/drivers/`
- 动态调试：`dynamic_debug/control`、`ftrace`（按需）
- Oops/panic：看 Call Trace、符号+偏移、寄存器、`vmlinux` + `System.map`/`addr2line`，注意内核版本/ABI/编译配置匹配；详细见 [[OOPS和PANIC排查]]、[[外挂移植和oops]]

### 5.3 现象 → 阶段 对照

| 现象 | 优先怀疑阶段 | 怎么查 |
|------|--------------|--------|
| U-Boot 显示 `Starting kernel` 后无输出 | `head.S` / 早期 console / DTB 地址 / `earlycon` 参数 | 确认 bootargs 有 earlycon；确认 x0/DTB 和 kernel 解压/加载地址；看是否卡在 MMU/页表 |
| 内核打印到一半卡住 | `setup_arch` / `memblock` / 页表 / 时钟/中断初始化 | 加 `loglevel=8`、`earlycon`、`initcall_debug`；对照最后一个日志定位 |
| 设备 probe 失败/驱动没生效 | DTS compatible/status、时钟/复位/供电/pinctrl、驱动是否编译、probe defer | 看 dmesg、`/sys/bus/platform/devices`、驱动是否匹配、依赖资源是否 ready |
| `Waiting for root device` | root=/rootwait、eMMC/存储驱动、分区 | 看 `/proc/cmdline`、存储驱动 probe 日志、设备节点是否出现 |
| `VFS: Cannot open root device` / VFS panic | root= 参数、分区、rootfstype、镜像 | 核对分区表/UUID/烧录镜像 |
| `No working init found` | rootfs 内容/init 可执行文件/动态库/架构 | 转 [[rootfs]]；检查 `/sbin/init`、权限、解释器与 `.so` |
| 运行中 Oops/panic | 驱动/内存/并发/ABI/栈破坏 | 保存完整 log、Call Trace、寄存器、`vmlinux`/符号表；对照复现条件 |

---

## 6. 面试速答 / 自测

### 6.1 30 秒口述卡

U-Boot 把 DTB 物理地址放 `x0` 跳到内核入口；ARM64 `head.S` 的 `primary_entry` 保存启动参数、切 EL1、建初始页表并开 MMU，`__primary_switched` 设栈/VBAR、清 BSS 后进 `start_kernel`。`start_kernel` 通过 `setup_arch` 解析 FDT/bootargs/memblock/PSCI，再初始化内存、调度、中断、定时器，`console_init` 后由 `rest_init` 创建 `kernel_init` 和 `kthreadd`，当前线程转 idle。`kernel_init` 里的 `kernel_init_freeable` 做 `smp_init`、`do_basic_setup`（`driver_init` + 按级别执行 `do_initcalls`），然后 `prepare_namespace` 挂 rootfs，最后按 `rdinit=`/`init=`/`/sbin/init` 等顺序 `run_init_process` 进入用户态。驱动主线是 `setup_arch` 展开 DTB → arch 级 initcall `of_platform_populate` 创建 `platform_device` → device 级驱动 `platform_driver_register` 按 compatible 匹配 → `really_probe` → `probe`，依赖未就绪可用 `-EPROBE_DEFER` 延后重试。

### 6.2 自测题

- U-Boot 跳到内核时，`x0` 传的是什么？为什么内核早期就能解析内存/命令行？
- `primary_entry` 为什么要先建临时页表再开 MMU？`__primary_switched` 做了哪些 C 环境准备？
- `start_kernel` 和 `rest_init` 的分界是什么？谁最终成为 idle、谁成为 pid 1？
- `setup_arch` 主要做哪几件事？`/chosen/bootargs`、memblock、PSCI/SMP 分别在哪里用到？
- initcall 有哪些级别？为什么 `platform_device` 的创建和平台驱动的 `platform_driver_register` 能按预期先后发生？
- DTS 里的节点什么时候变成 `device_node`、什么时候变成 `platform_device`、什么时候真正 `probe`？
- `-EPROBE_DEFER` 是什么场景？怎么排查一个 probe 失败/延迟的设备？
- `devm_*` 解决什么问题？什么时候释放？
- `request_threaded_irq()` 的硬中断 handler 和线程 handler 有什么区别？中断上下文为什么不能睡眠？
- `root=`、`rootwait`、`rdinit=`、`init=` 分别在内核哪里生效？`Waiting for root device` / `No working init found` 怎么排查？
- CMA 和 IOMMU 各自解决什么问题？没有 IOMMU 时多媒体设备为什么常需要连续物理内存？
- 拿到一份 Oops/panic log，你的分析顺序是什么？内核版本/ABI/编译配置不一致会带来什么干扰？
=======
# kernel 启动流程

> 相关：[[启动链]] · [[uboot]] · [[rootfs]] · [[README]]

### 启动概况
汇编建环境 → start_kernel → rest_init 拆线程 → <mark style="background: #BBFABBA6;">initcall 探驱动</mark> → mount root → exec init。

### 详细流程
#### 阶段一：汇编入口 head.S
uboot跳进内核后执行的第一段内核代码。
##### 内核真实入口primary_entry
头部_head最先调用primary_entry。
```
primary_entry
  ├─ preserve_boot_args     //先确定启动参数。比如x0=fdt物理地址（dtb地址）
  ├─ init_kernel_el          // 进入合适的 Exception Level，权限等级，内核是el1
  ├─ set_cpu_boot_mode_flag
  ├─ __create_page_tables    // 建立初始页表（identity + kernel map）
  ├─ __cpu_setup             // [proc.S] 为开 MMU 做准备
  └─ __primary_switch
       ├─ __enable_mmu        //开MMU，给cpu虚拟地址使用
       └─ __primary_switched   搭建c环境
            ├─ 设栈、VBAR、FDT 物理地址交给 C 全局变量，挂fdt
            ├─ 清 BSS
            ├─ early_fdt_map(x21)
            └─ b start_kernel     // 进入 C 
```


#### 阶段二：start_kernel 主函数
内核的第一个c函数，把裸硬件+页表变成了可调度的操作系统。
##### 执行顺序
```
asmlinkage __visible void __init start_kernel(void)
{
    local_irq_disable();
    boot_cpu_init();
    pr_notice("%s", linux_banner);     // 打印功能，串口首次进linux内核
    setup_arch(&command_line);         // 解析 FDT，memblock初始化等
    setup_command_line(command_line);  // 保存到 saved_command_line
    parse_early_param();               
    build_all_zonelists(NULL);
    page_alloc_init();
    mm_init();                        
    sched_init();
    init_IRQ();
    time_init();
    local_irq_enable();                // 首次真正打开中断
    console_init();                    // printk 控制台可用
    ... /* vfs / proc / cgroup 等大量子系统 */
    arch_call_rest_init();             // rest_init()，本函数实质结束

}
```
其中<mark style="background: #BBFABBA6;">setup_arch</mark>比较复杂，应该是解析板级信息，后续再拓展吧。主要完成以下功能：
1. 读 FDT（含 `/chosen/bootargs`）— 拿到串口、root 等命令行；
2. 认内存 — 知道 DDR 有多大、哪些能用；
3. 展开设备树 — 以后驱动才能按节点找硬件；
4. 摸清 CPU/电源 — 几个核、怎么通过 PSCI/ATF 管它们。

##### rest_init 与 kernel_init
###### rest_init — 启动模型的「分水岭」
```
noinline void __ref rest_init(void)
{
    pid = kernel_thread(kernel_init, NULL, CLONE_FS);  // → pid 1 候选
    pid = kernel_thread(kthreadd, NULL, CLONE_FS | CLONE_FILES);
    complete(&kthreadd_done);
    schedule_preempt_disabled();
    cpu_startup_entry(CPUHP_ONLINE);   // 当前线程 → idle，永不回到 start_kernel
}
```
start_kernel结束，同时创建kernel_init,kthreadd线程，start_kernel变空闲，kernel_init挂文件系统等。后续真正的继续启动再<mark style="background: #BBFABBA6;">kernel_init</mark>完成
###### kernel_init → kernel_init_freeable
```
static int __ref kernel_init(void *unused)
{
    kernel_init_freeable();   // 含 SMP、initcalls、挂 rootfs
    free_initmem();           // 释放 __init 段
    system_state = SYSTEM_RUNNING;
    /* 下面尝试 exec 用户态 init */
    ...
}
```
```
static void __init kernel_init_freeable(void)
{
    wait_for_completion(&kthreadd_done);
    smp_init();
    sched_init_smp();
    do_basic_setup();         // ★ 驱动initcall
    console_on_rootfs();
    ...
    if (init_eaccess(ramdisk_execute_command) != 0) {
        ramdisk_execute_command = NULL;
        prepare_namespace();  // ★ 挂rootfs
    }
}
```
do_basic_setup()：基础环境没问题了，开始在这一步装驱动，跑各种子系统的初始化，大致流程如下：
```
static void __init do_basic_setup(void)
{
    cpuset_init_smp();
    driver_init();        //驱动模型bus/class就绪
    init_irq_proc();
    do_ctors();
    usermodehelper_enable();
    do_initcalls();      //启用板子上的设备，emmc，显示，摄像头等
}
```
<mark style="background: #BBFABBA6;">do_initcalls</mark>按固定顺序，把内核编译时登记好的一大串「开机初始化函数」挨个执行一遍。
```
static void __init do_initcalls(void)
{
    for (level = 0; level < ...; level++)
        do_initcall_level(level, command_line);
}
static void __init do_initcall_level(int level, char *command_line)
{
    parse_args(...);   // 本级别相关的内核参数
    for (fn = initcall_levels[level]; fn < initcall_levels[level+1]; fn++)
       do_one_initcall(...);   // ★ 逐个调用 xxx_init()

}
```
**拓展：怎么和DTS接上的**
###### 首先level级别分类：
early → pure(0) → core(1) → postcore(2) → arch(3）→ subsys(4) → fs(5) → device(6) → late(7)。
分两步在<mark style="background: #BBFABBA6;">do_initcalls</mark>接上：
```
启动早期（setup_arch）
  .dtb ──unflatten──► device_node 树
                      （只是数据，没人去操作硬件）
do_initcalls ① arch 级
  遍历 node（status!=disabled）
  ──populate──► platform_device 挂到 platform 总线
                 （还在「等人认领」，没 probe）-
do_initcalls ② device 级
  foo_init → platform_driver_register
  总线比对 compatible
  命中 → foo_driver.probe(dev)
  （这时才 ioremap / 申请中断 / 注册 /dev/...）
```
① 负责「造出设备对象」；② 负责「谁来操作这类硬件」。  
顺序靠 initcall 级别保证（populate 在 arch，多数驱动在 device）。
###### `compatible` 就是匹配钥匙
一边在 DTS：
```
compatible = "rockchip,rk3568-dw-mshc";
status = "okay";
```
一边在驱动：
```
static const struct of_device_id foo_of_match[] = {
    { .compatible = "rockchip,rk3568-dw-mshc" },
    { /* sentinel */ }
};
static struct platform_driver foo_driver = {
    .probe = foo_probe,
    .driver = {
        .of_match_table = foo_of_match,
    },
};
```
#### 阶段三：挂载 rootfs
##### prepare_namespace
```
void __init prepare_namespace(void)
{
    if (root_delay)
        ssleep(root_delay);
    wait_for_device_probe();          // 等 eMMC 等设备 probe
    if (saved_root_name[0]) {
        ROOT_DEV = name_to_dev_t(saved_root_name);  // 解析 root=
       ...
    }
    if (initrd_load())
        goto out;
    if ((ROOT_DEV == 0) && root_wait) {  // rootwait
        while (... name_to_dev_t(saved_root_name) == 0)
            msleep(5);
    }
    mount_root();
out:
    devtmpfs_mount();
    init_mount(".", "/", NULL, MS_MOVE, NULL);
    init_chroot(".");
}
```
#####  root= 参数
```
__setup("root=", root_dev_setup);   // → saved_root_name
```
##### mount_root
```
void __init mount_root(void)
{
    create_dev("/dev/root", ROOT_DEV);
    mount_block_root("/dev/root", root_mountflags);  // 通常 ext4
}
```
#### 常见挂载失败
1. `VFS: Cannot open root device`：UUID 错、分区名错；
2. `Waiting for root device`：缺 `rootwait`，或 eMMC 驱动未起；
3. `Kernel panic - not syncing: VFS`：镜像坏 / `rootfstype` 不匹配。
####  阶段四：启动 init 进程
##### 启动顺序概况
```
static int __ref kernel_init(void *unused)
{
    kernel_init_freeable();
    free_initmem();
    system_state = SYSTEM_RUNNING;
    if (ramdisk_execute_command)
        run_init_process(ramdisk_execute_command);
    if (execute_command)                 // init= 内核参数
        run_init_process(execute_command);
    if (CONFIG_DEFAULT_INIT[0])
        run_init_process(CONFIG_DEFAULT_INIT);
    try_to_run_init_process("/sbin/init");   // ★ Buildroot 默认
    try_to_run_init_process("/etc/init");
    try_to_run_init_process("/bin/init");
    try_to_run_init_process("/bin/sh");
    panic("No working init found...");
}
```
##### run_init_process
```
static int run_init_process(const char *init_filename)
{
    pr_info("Run %s as init process\n", init_filename);
    return kernel_execve(init_filename, argv_init, envp_init);
}
```
串口可以看到：Run /sbin/init as init process。此后进入buildroot。
>>>>>>> 628c4ca1e6609fabb1021467ee8798a27e29b2b0
