# uboot

> 相关：[[启动链]] · [[kernel]] · [[rootfs]] · [[README]]

<<<<<<< HEAD
## 0. 定位与源码地图

U-Boot 的职责：从前级 loader 接管 CPU，建立最小可用系统/驱动，按 `bootcmd` 把内核、DTB、ramdisk 加载到内存并跳转 Linux。

### 版本与配置锚点

- 本文源码：**U-Boot 2017.09（Rockchip RK3562 定制）**，位于 SDK 的 `u-boot/` 目录
- 当前板级配置：`u-boot/configs/hzhy_rk3562_sp_defconfig`
- 关键宏（`hzhy_rk3562_sp` 配置）：

| 宏 | 值 | 含义 |
|----|----|------|
| `CONFIG_SYS_TEXT_BASE` | `0x00200000` | 完整 U-Boot 链接/加载地址 |
| `CONFIG_SYS_INIT_SP_ADDR` | `0x00c00000` | 完整 U-Boot 重定位前的初始栈顶 |
| `CONFIG_SYS_MALLOC_F_LEN` | `0x80000` | 早期 malloc 区大小 |
| `CONFIG_BOOTDELAY` | `0` | autoboot 默认等待时间 |
| `CONFIG_BAUDRATE` | `115200` | 控制台波特率（实板以手册/串口 log 为准） |

### 源码文件地图

| 文件 | 职责 |
|------|------|
| `arch/arm/cpu/armv8/start.S` | CPU 复位入口、异常向量、cache/errata、`lowlevel_init`，最后跳 `_main` |
| `arch/arm/lib/crt0_64.S` | 建初始栈/gd，调 `board_init_f`，返回后调 `relocate_code`，清 BSS，跳 `board_init_r` |
| `common/init/board_init.c` | `board_init_f_alloc_reserve` / `board_init_f_init_reserve`：预留早期 malloc 与 gd |
| `common/board_f.c` | 重定位前初始化函数表 `init_sequence_f[]` |
| `common/board_r.c` | 重定位后初始化函数表 `init_sequence_r[]`，最后进 `run_main_loop` |
| `common/main.c`、`common/autoboot.c` | 主循环、命令行、`bootdelay`、`bootcmd` |
| `common/bootm.c`、`cmd/bootm.c` | `bootm` / `bootz` / `booti` 等加载与跳转内核 |
| `fit/u-boot.its`、`make.sh` | FIT 镜像描述与 Rockchip 打包流程 |

---

## 1. 启动全貌

### 1.1 F / R 两阶段

| 阶段 | 含义 | 运行环境 |
|------|------|----------|
| **F 阶段**：`board_init_f()` | **重定位前**的早期 C 初始化 | 早期栈 / 早期 malloc / gd 已建立；完整全局数据与 BSS 还不可依赖；负责把 U-Boot 重定位需要的信息准备好 |
| **R 阶段**：`board_init_r()` | **重定位后**的完整 C 初始化 | 代码已搬到 RAM 高端，BSS 清零，完整 malloc/栈/gd 可用；初始化驱动、存储、控制台，进入主循环 |

> F/R 不要简单理解成“DDR 没开 / DDR 已开”。在 RK3562 这套平台上，完整 U-Boot 由前级 loader 加载，**通常 DDR 已经由前级完成训练**，初始栈在 `CONFIG_SYS_INIT_SP_ADDR = 0x00c00000`。F 的核心含义是 **“重定位前的早期 C 环境”**，通用 U-Boot 概念里它也可能运行在片上 SRAM。

### 1.2 gd + 早期栈 + 重定位内存图

```text
F 阶段（重定位前）：
  0x00200000    U-Boot 代码（链接/加载地址）
  ...
  0x00c00000    初始栈顶 sp
       ├── 向下：early malloc 区（CONFIG_SYS_MALLOC_F_LEN = 0x80000）
       └── 再向下：gd（struct global_data）  ← x18 固定保存 gd 指针
  BSS / 普通全局变量此时不可依赖
```

```text
R 阶段（重定位后）：
  RAM 顶端
    ├── 预留区（从高地址往低地址划）
    │     DCache/MMU 页表、video、U-Boot 重定位代码、malloc、
    │     board info、gd、FDT、bootstage、stack ...
    ├── 可用内存
    └── 低端 RAM 留给 kernel / ramdisk / DTB
```

要抓住的三句话：

1. `gd` 不是普通全局变量，编译期用 `-ffixed-x18` 固定由 **`x18`** 保存指针。
2. `board_init_f()` 负责算 `ram_top / relocaddr`，并从高地址向下划分预留区。
3. **ARM64 上 `relocate_code()` 是 `board_init_f()` 返回后由 `crt0_64.S` 调用的**，不是 `board_init_f()` 内部调用。

---

## 2. 主线检查点

### 2.1 汇编入口 `start.S`

`_start` → `reset` → `save_boot_params` → 按当前 EL 设置异常向量（VBAR）→ cache/CPU errata → `lowlevel_init` → `bl _main`。

这部分只做“把 CPU 带到可以跑 C 代码的最小环境”。`start.S` 之前还有 BootROM / 前级 loader / SPL 等。

### 2.2 C 运行时 `crt0_64.S`：`_main`

1. 加载初始栈：完整 U-Boot 用 `CONFIG_SYS_INIT_SP_ADDR`，SPL/TPL 有各自分支。
2. `board_init_f_alloc_reserve()`：从栈顶向下留出 **early malloc + gd**。
3. `board_init_f_init_reserve()`：清空 gd、记录早期 malloc 基址；`mov x18, x0` 让 `x18` 指向 gd。
4. `board_init_f_boot_flags()`：设置波特率/早期串口参数，Rockchip 可覆盖。
5. 调 `board_init_f()`。
6. `board_init_f()` 返回后：从 gd 取新栈 `start_addr_sp`、新 gd `new_gd`，调 `relocate_code()`。
7. 从 `relocation_return` 返回后：`c_runtime_cpu_setup()` → 清 BSS → 调 `board_init_r(gd, dest_addr)`。

> SPL 构建路径里还有 `spl_relocate_stack_gd` 等分支；本文主线看完整 U-Boot proper 即可。

### 2.3 早期初始化 `board_init_f()`（`board_f.c`）

函数本身很短：初始化 `gd->flags`，然后 `initcall_run_list(init_sequence_f)`，任何一项返回非 0 就 `hang()`。按**检查点**看，不按函数流水账背：

| 检查点 | 关键函数 | 得到什么 |
|--------|----------|----------|
| 设备树 + 早期内存 | `fdtdec_setup`、`initf_malloc` | 控制 FDT 可用；early malloc 可用 |
| CPU / SoC / 早期 DM | `arch_cpu_init`、`mach_cpu_init`、`initf_dm` | CPU/SoC 基础初始化、驱动模型早期环境 |
| 定时器 / 环境 / 串口 / 早期控制台 | `timer_init`、`env_init`、`serial_init`、`console_init_f` | 定时、env 框架、串口和早期 `printf` |
| DRAM 与重定位布局 | `dram_init`、`setup_dest_addr`、`reserve_*`、`setup_reloc` | 知道 RAM 大小；算出重定位目标；预留页表/U-Boot/malloc/board/gd/FDT/stack 等 |

补充几个容易踩的点：

- **`dram_init` 不是“第一次点 DDR”**。当前 Rockchip 实现从 loader 传入的 DRAM 参数解析内存大小并填 `gd->ram_size`；DDR 训练在前级 loader / TPL / SPL。
- `setup_dest_addr()`：`gd->ram_top` 由 RAM 顶端算出，`gd->relocaddr = gd->ram_top`。
- `reserve_*` 系列从 `relocaddr` 往下扣，给 MMU 页表、video、U-Boot、malloc、board info、gd、FDT、bootstage、stack 预留空间。
- `arch_cpu_init` / `mach_cpu_init` 等是 SoC/板级钩子：U-Boot 通用框架里是 `__weak`，Rockchip 在自己的 `.c` 里实现同名函数，链接时覆盖默认实现。

### 2.4 后期初始化 `board_init_r()`（`board_r.c`）

同样是一个函数表 `init_sequence_r[]`，按检查点理解：

| 检查点 | 关键函数 | 作用 |
|--------|----------|------|
| 重定位收尾 | `initr_reloc`、`initr_caches`、`initr_reloc_global_data` 等 | 修正重定位后的全局数据，使能 cache/地址映射 |
| malloc 与中断 | `initr_malloc`、`interrupt_init`、`initr_enable_interrupts` | 完整堆、中断初始化/使能 |
| 设备树与完整 DM | `initr_of_live`、`initr_dm` | OF live 树、完整驱动模型 |
| 板级初始化与存储 | `board_init`、`initr_mmc` 等 | 板级芯片/外设初始化，eMMC 等存储可用 |
| 控制台 | `initr_serial`、`stdio_add_devices`、`console_init_r` | 完整控制台、多设备输出 |
| 晚期板级 | `board_late_init` | Rockchip 启动模式、logo、env fixup、cmdline 处理、下载模式等 |
| 进入主循环 | `run_main_loop` | 调用 `main_loop()` |

`console_init_f` / `console_init_r` 的区别：

- `console_init_f`：**重定位前的早期 console**，只做简单串口打印。
- `console_init_r`：**完整 console 框架**，此时 DM/stdio 设备已就绪，可多设备、与环境配置配合。

### 2.5 主循环与命令行

```text
run_main_loop()
  for (;;)
    main_loop()
      cli_init()
      run_preboot_environment_command()      // preboot 环境变量
      s = bootdelay_process()                // 读 bootdelay / bootcmd 等
      cli_process_fdt(s)
      autoboot_command(s)                    // 条件满足则 run_command_list(bootcmd)
      cli_loop()                             // 未自动启动/被中断 → 进入命令行
      panic("No CLI available")
```

关键点：

- `bootdelay_process()` 读 `bootdelay`（env，或控制 FDT 里的配置），选择 `bootcmd`；若启用 bootcount/limit，还会看 `failbootcmd` / `altbootcmd`。
- `autoboot_command(s)`：`stored_bootdelay != -1 && s && !abortboot(stored_bootdelay)` 时执行 `run_command_list(s, -1, 0)`。
- `abortboot()` 在 `bootdelay` 期间等待按键/`Ctrl+C` 等，可打断自动启动进入命令行；当前默认 `CONFIG_BOOTDELAY=0`。
- `run_main_loop()` 的 `for (;;)` 是兜底重入，不是“autoboot 失败专用路径”；正常自动启动被中断或没有可执行的 bootcmd 时会进入 `cli_loop()`。
- 命令行阻塞路径：`cli_loop()` → `cli_simple_loop()` → `cli_readline()` → `getc()` 等串口输入，出现 `=>` 提示符。

### 2.6 启动 Linux

`bootcmd` 是一个环境变量命令串，常见落到 `bootm` / `bootz` / `booti` / `boot_android` / `boot_fit` 等命令：

1. 从存储/分区/文件系统读镜像到内存（或 FIT 中包含镜像）。
2. 解析镜像，找到 kernel、DTB、ramdisk。
3. 准备 `bootargs`、修正/传递 FDT。
4. 完成必要的清理/关机式操作，跳转到内核入口，不再返回。

> Rockchip 当前 SDK 的 `RKIMG_BOOTCOMMAND` 可能是多级 fallback（例如 `boot_android` → `boot_fit` → `bootrkp` → `distro_bootcmd`，按 Kconfig 宏分支展开）。**实际 `bootcmd` 以板上 `printenv bootcmd` 为准**，不要只按一条 `boot_android` 记。

---

## 3. 关键机制

### 3.1 gd / x18 / 早期 malloc

- `struct global_data` 保存 U-Boot 早期和全局状态：`flags`、`baudrate`、`ram_size`、`ram_top`、`relocaddr`、`reloc_off`、`new_gd`、`start_addr_sp`、`fdt_blob`、`malloc_base`、`bd` 等。
- 重定位前没有完整的普通全局变量/BSS 可用，很多信息只能通过 `gd` 传递。
- `board_init_f_alloc_reserve()` 从初始栈顶向下扣掉 early malloc 和 gd；gd 位于预留区最底部附近，x18 指向它。

### 3.2 重定位与预留区

- `setup_dest_addr()` 把 `relocaddr` 设为 RAM 顶端（再由 board/usable RAM top 修正）。
- 依次 `reserve_*` 后，`relocaddr` 落到最终 U-Boot 目标地址；`setup_reloc()` 准备 `reloc_off`、新 gd、新栈等信息。
- `relocate_code()` 把 U-Boot 代码/数据搬到新地址并修正重定位表；之后 `crt0_64.S` 切到新 gd/栈，清 BSS，进 `board_init_r()`。

### 3.3 设备树与驱动模型（DM）

- `fdtdec_setup` 在 F 阶段很早的阶段准备好控制 FDT。
- F 阶段 `initf_dm` 只是早期 DM 环境（为早期串口/定时器等服务）；完整 `initr_of_live` / `initr_dm` 在 R 阶段建立。
- 设备的真正 `bind/probe` 通常发生在后续使用或驱动注册/初始化时；不要把所有驱动都当成 `init_sequence_f/r` 里直接初始化的。

### 3.4 env / bootcmd

- `env_init` 在 F 阶段初始化环境变量框架；`bootdelay_process()` 读 `bootdelay`、`bootcmd` 等。
- `preboot`：进入自动启动前的预执行环境命令。
- `bootcount` / `bootlimit` 场景下可能改走 `altbootcmd`，POST 失败场景下可能走 `failbootcmd`。
- 改默认启动参数要区分：编译进镜像的默认 env（头文件/`CONFIG_*`）vs 板上实际存储的 env；以 `printenv` 为准。

---

## 4. RK3562 落地

### 4.1 前导链与镜像关系

通用理解：

```text
MaskROM（芯片固化）
  → 前级 loader：DDR 训练 + SPL/ATF 等（具体由 SDK 的 RKBOOT ini / rkbin 配置决定）
  → U-Boot proper（uboot.img / FIT 中的 U-Boot）
  → 按 bootcmd 加载 kernel + DTB（+ ramdisk）并跳转
```

SPL 的角色：体积小，能懂内存和 FIT，识别启动介质，解析 FIT/加载下一阶段镜像到目标地址。

当前 SDK 里要注意区分：

| 位置/产物 | 是什么 |
|-----------|--------|
| `u-boot/u-boot`、`u-boot/u-boot.bin` | 完整 U-Boot proper（及二进制） |
| `u-boot/u-boot.dtb`、`u-boot/fit/u-boot.its` | U-Boot 自己的 DTB 与 FIT 描述（含 U-Boot、ATF、OP-TEE、U-Boot DTB 等） |
| `u-boot/spl/`、`u-boot/tpl/` | SPL/TPL 构建产物（由同一源码树按配置编出） |
| `u-boot/uboot.img` | 最终 U-Boot 烧录镜像 |
| SDK 的 `rkbin/` | 厂商预编译的 DDR 初始化、SPL/loader、BL31/OP-TEE/USB plug 等二进制；**不是 U-Boot 源码直接编出来的**，替换/裁剪需对应原厂资料 |

> “MiniLoaderAll.bin = DDR 训练 + SPL 合体”可以作为通用帮助理解，但 **RK3562 实际 loader 组成、哪个 SPL/ATF 被打进 FIT、启动介质顺序**，以 SDK 的 RKBOOT 配置和实板串口 log 为准。

### 4.2 SDK 构建链（实际入口）

```text
device/rockchip/rk3562/hzhy_rk3562_sp_defconfig
  RK_UBOOT_CFG="hzhy_rk3562_sp"
  RK_UBOOT_SPL=y
        ↓
device/rockchip/common/scripts/mk-loader.sh
  ./make.sh $RK_UBOOT_CFG ...
        ↓
u-boot/make.sh
  找 configs/${ARG_BOARD}_defconfig
  → make ${ARG_BOARD}_defconfig
  → 编译 U-Boot / SPL / TPL / FIT / uboot.img
```

`u-boot/make.sh` 还提供 `./make.sh <board>`、`./make.sh uboot`（打包 `uboot.img`）、`--tpl --spl`（打包 loader）等子命令；裁剪/改配置后走 SDK 构建流程会重新按 defconfig 生成 `.config`。

### 4.3 定制 / 裁剪入口

| 想改什么 | 改哪里 | 注意 |
|----------|--------|------|
| 裁功能、裁体积、裁命令/驱动 | `configs/<board>_defconfig`；通过 `menuconfig` 看依赖后 `savedefconfig` 保存 | **不要长期手改生成物 `.config`**；例如 Android bootloader/AVB/fastboot/USB/ETH/MTD/SPI 等按产品取舍；当前启动链必需的 MMC、FIT/AVB（若启用）、串口 console、SoC/DM 基础不能盲删 |
| 板级初始化/下载模式/logo/late init | `arch/arm/mach-rockchip/board.c` 的 `board_init`、`board_late_init`、`board_init_f_boot_flags`；`board/rockchip/evb_rk3562/board.c` | 这些是板级/SoC 钩子；注意初始化顺序和 weak 覆盖关系 |
| U-Boot 设备树 | `arch/arm/dts/rk3562-evb.dts`、`rk3562-u-boot.dtsi` | 默认 `CONFIG_DEFAULT_DEVICE_TREE="rk3562-evb"`；注意 U-Boot DTS 与内核 DTS 是两份 |
| 默认启动命令 / bootargs | `include/configs/rk3562_common.h`、`include/configs/rockchip-common.h`（`RKIMG_BOOTCOMMAND`）及 env 配置 | 实际以板上 `printenv bootcmd bootargs` 为准；注意多级 fallback |
| FIT/镜像组合、打包 | `fit/u-boot.its`、`make.sh` / SDK 打包脚本 | 涉及 U-Boot、ATF、OP-TEE、DTB 等；注意大小限制和签名/安全启动约束 |
| SoC/驱动代码功能开发 | `arch/arm/mach-rockchip/rk3562/rk3562.c`、`drivers/`、`common/`、`cmd/` | 新功能、修 bug、加命令 |
| 前级 loader / DDR / ATF | `rkbin/`、SDK 的 RKBOOT ini | 预编译件，通常不是改 U-Boot 源码就能改；需要原厂/板厂源码或配置支持 |

裁剪实操建议：

```text
1. cp configs/hzhy_rk3562_sp_defconfig configs/<myboard>_defconfig
2. 编辑 defconfig 或用 menuconfig 检查依赖，保存回 defconfig
3. 走 SDK 构建流程 / u-boot/make.sh <myboard> 编译
4. 对比 u-boot.bin、uboot.img 体积和 .config 生效项
5. 烧板验证：串口能进 U-Boot、能加载 kernel/DTB、能启动到 rootfs
```

### 4.4 实板串口 log 对照模板（待填）

| 阶段 | 串口 log 关键词 | 对应检查点 | 实板记录 |
|------|-----------------|------------|----------|
| 前级 loader / SPL | loader 版本、DDR 初始化日志 | BootROM → loader/SPL | 待填 |
| U-Boot 入口 | `U-Boot 2017.09 ...` | `start.S` → `_main` → `board_init_f` | 待填 |
| DRAM | `DRAM: xxx MiB` | `dram_init` / `show_dram_config` | 待填 |
| 存储 | `MMC: ...` | `initr_mmc` | 待填 |
| 控制台/板级晚期 | 板级初始化、logo/启动模式输出 | `console_init_r` / `board_late_init` | 待填 |
| 跳转内核 | `Starting kernel ...` | `boot_jump_linux` | 待填 |
| 用户态 | `Run /sbin/init ...` | 见 [[kernel]] / [[rootfs]] | 待填 |

---

## 5. 调试与失败路径

| 现象 | 优先怀疑阶段 | 怎么查 |
|------|--------------|--------|
| 串口完全无输出 | `start.S` / 早期 UART / 前级 loader 没起来 | 查调试串口引脚/电平/波特率、供电、启动介质/拨码、loader；确认调试 UART 配置（当前配置有 `CONFIG_DEBUG_UART`，实际串口以板子原理图为准） |
| 有早期打印但卡住 | `board_init_f`：FDT/early malloc、DRAM 参数、`setup_dest_addr`、reserve、重定位 | 看串口停在哪一步；打开 DEBUG/bootstage 辅助；检查 DRAM 参数和重定位地址 |
| 已打印 U-Boot banner，但还没到命令行/命令异常 | `board_init_r`：DM、`board_init`、MMC、console、`board_late_init` | 看停在哪项初始化；结合 `CONFIG_DM_WARN`/debug log；检查存储和驱动 probe |
| 进命令行但内核不启动 | `bootcmd`、`bootargs`、镜像格式、分区、AVB/FIT | `printenv bootcmd bootargs`、`mmc list`、`mmc dev/info`、`md` 看内存、手工 `bootm`/`boot_fit`/`bootz` |
| 显示 `Starting kernel ...` 后失败 | 已进入内核阶段 | 转 [[kernel]] 查 `root=`/`rootwait`、DTB、init 等 |
| 出现 `=>` 提示符 | `cli_loop()` 在等串口输入 | 正常命令行；检查 `bootdelay` 是否被改/启动被按键打断 |

常用 U-Boot 命令：`printenv`、`setenv`、`saveenv`（看配置是否支持持久化 env）、`mmc list`、`mmc dev`、`mmc info`、`md`、`bootm`、`bootz`、`boot_fit`、`boot_android`、`reset`。

---

## 6. 对比与面试速答

### 6.1 通用总结

**可复用的中段（各厂商大体一样）：**

完整 U-Boot 入口 `start.S` → C 运行时 → `board_init_f` → 重定位 → `board_init_r` → `main_loop` → `bootdelay`/`abortboot` → 执行 `bootcmd` 之前。

**个性化两端：**

1. `start.S` 之前：BootROM / TPL / SPL / MiniLoader（以及 RK 的 DDR 二进制、部分平台的 ATF 等），把 U-Boot 送到可执行地址。
2. `bootcmd` 及之后：从哪取内核（分区/文件路径）、镜像格式（`boot.img` / `zImage`+dtb / FIT）、用哪条启动命令落到 Linux。

### 6.2 RK3562：Android / FIT 启动链

```text
main_loop()
  → autoboot_command()
    → run_command_list(bootcmd)
      → do_boot_android()
        → android_bootloader_boot_flow()
            1. 读 misc 分区 → 判断 normal / recovery / fastboot
            2. 从 boot / recovery 分区加载 boot.img
            3. 组装 command line → 写入 bootargs
            4. android_bootloader_boot_kernel()
                 → do_bootm_states()
                     ├─ FINDOS / FINDOTHER：解析 boot.img / 找 dtb 等
                     ├─ LOADOS：加载 kernel、dtb、ramdisk 到内存并 lmb_reserve 预留
                     └─ OS_GO：boot_selected_os() → do_bootm_linux()
                                → boot_jump_linux() → 跳 Linux entry（不再返回）
```

补充：`android_bootloader_boot_flow()` 的四步可以概括为 **读 misc 定模式 → 加载 boot.img → 组装 bootargs → 调 `android_bootloader_boot_kernel()`**；`do_bootm_states` 阶段完成解析、加载、跳转三件事。其他启动路径（`boot_fit` / `bootz` / `booti`）最终也汇入 `do_bootm_states` → `do_bootm_linux` → `boot_jump_linux`。

### 6.3 i.MX6ULL：bootz 流程（对比用）

```text
board_init_r
  → run_main_loop
    → main_loop()
      → bootdelay_process()
      → autoboot_command(bootcmd)
        → run_command_list(bootcmd)
          ├─ findfdt                       定 fdt_file
          ├─ mmc dev / mmc rescan
          ├─ loadimage：fatload zImage 进 loadaddr
          └─ mmcboot
              ├─ mmcargs：setenv bootargs
              ├─ loadfdt：fatload dtb 进 fdt_addr
              └─ bootz ${loadaddr} - ${fdt_addr}
                    → do_bootz() → do_bootm_states()
                    → do_bootm_linux()
                        ├─ boot_prep_linux() 准备 bootargs / dtb
                        └─ boot_jump_linux() → kernel_entry()
```

i.MX6ULL 的 `bootcmd` 本质就是一条环境变量脚本链：`findfdt → mmc dev/rescan → fatload zImage/dtb → bootz`；和 RK3562 的主要差异在**前级 loader / 镜像格式 / 启动命令**，而不是 `main_loop → autoboot_command` 这段主循环。

### 6.4 面试速答 / 自测

- **F 阶段和 R 阶段区别？** F 是重定位前的早期 C 环境，靠 gd 传递信息、完整全局数据和 BSS 不可用；R 是重定位后的完整 RAM 环境，初始化 DM/存储/控制台并进入主循环。
- **为什么需要 `gd` 和 early malloc？** 重定位前完整内存管理尚未建立，用固定寄存器 x18 指向 gd，加上栈顶预留的早期 malloc，才能跑早期 C 初始化并保存后续要用的地址/状态。
- **谁调用 `relocate_code()`？** ARM64 上是 `board_init_f()` 返回后由 `crt0_64.S` 调用；重定位把 U-Boot 搬到 RAM 高端，切新 gd/栈，清 BSS，再进 `board_init_r()`。
- **`dram_init` 做什么？** 解析/登记 RAM 大小到 `gd->ram_size`；DDR 训练通常在更早的 loader/TPL/SPL，不在完整 U-Boot 这里第一次点 DDR。
- **DM 和 OF 什么时候就绪？** F 阶段 `fdtdec_setup` + `initf_dm` 是早期环境和早期 DM；R 阶段 `initr_of_live` + `initr_dm` 才建立完整 OF live 树和驱动模型。
- **`console_init_f` 和 `console_init_r` 区别？** 前者是重定位前早期简单打印；后者是 DM/stdio 设备就绪后的完整控制台框架。
- **`bootcmd` 怎么执行？** `main_loop` → `bootdelay_process` 取 `bootcmd` → `autoboot_command` 在未中断且 delay 条件满足时 `run_command_list(bootcmd)`；被 `abortboot` 打断则进 `cli_loop()`。
- **要裁剪 U-Boot 改哪里？** 主要改 `configs/<board>_defconfig` + Kconfig（`menuconfig`/`savedefconfig`），不要手改生成物 `.config`；板级行为/DTS/env/镜像打包分别看 `board/`、`arch/arm/dts/`、`configs`/头文件、`fit/u-boot.its` 和 `make.sh`；`rkbin` 是厂商预编译件。
- **怎么按串口 log 定位启动问题？** 无输出看 `start.S`/早期 UART/前级 loader；早期卡住看 `board_init_f`（FDT/DRAM/reserve/重定位）；banner 后卡住看 `board_init_r`（DM/存储/console/`board_late_init`）；进 CLI 后 boot 失败看 `bootcmd`/`bootargs`/镜像/分区/AVB；出现 `Starting kernel` 之后转内核笔记。
- **30 秒口述卡：** U-Boot 2017.09（RK3562 定制）从 `start.S` → `_main` → `board_init_f`：建 early malloc/gd，初始化控制 FDT、串口/定时器、登记 DRAM、算重定位布局；返回后由 `crt0_64.S` 调 `relocate_code` 搬到 RAM 高端，清 BSS，进 `board_init_r` 完成完整 DM/存储/控制台/`board_late_init`；再进 `main_loop`，经 `bootdelay`/`autoboot` 执行 `bootcmd` 加载 kernel/DTB 并跳转。RK3562 前级 loader 负责 DDR/SPL，U-Boot proper 在 `uboot.img`/FIT 中；裁剪主要改 defconfig/Kconfig，板级和镜像按需改对应目录。
=======
## 启动概况
F 阶段 → 重定位 → R 阶段 → 主循环。
F:board_init_f(): f=flash/早期，栈在sarm，ddr这时候可能没启用，bss不可用。
R:board_init_r()R=ram，重定位后跑在ddr,此时完整 C 环境。

## 详细流程
### 阶段一：汇编入口 start.s
CPU 复位后执行的第一段 U-Boot 代码（Mask ROM / SPL 加载到这里后从此运行），这阶段CPU已经启动了。

### 阶段二：C 运行时 crtXX.S
执行"_main"，大致流程如下：
1. board_init_f_alloc_reserve：设置栈指针 sp、分配 gd；
2. <mark style="background: #BBFABBA6;"><mark style="background: #FFF3A3A6;">==board_init_f()==</mark></mark>：早期 C 初始化；
3. relocate_code()：完整 U-Boot：搬到 DDR；
4. c_runtime_cpu_setup()：重定位后刷新异常向量基址；
5. <mark style="background: #BBFABBA6;">board_init_r</mark>()：C 初始化。

### 阶段三：早期初始化 board_init_f.c
```
void board_init_f(ulong boot_flags)
{
    gd->flags = boot_flags;
    if (initcall_run_list(init_sequence_f))
        hang();
}
```
主要是init一个函数表：init_sequence_f，大致流程如下：
1. `arch_cpu_init`：架构级 CPU 初始化 ；
2. `mach_cpu_init`： SoC 级初始化（Rockchip → rk3562.c）；
3. `initf_dm`：驱动模型早期初始化 ；
4. `timer_init` ： 定时器 ；
5. `env_init`：环境变量框架；
6. <mark style="background: #BBFABBA6;">`serial_init` / `console_init_f`</mark> ：串口、早期控制台；
7. <mark style="background: #BBFABBA6;">`dram_init`</mark>： **初始化 DDR**（关键）；
8. `setup_dest_addr`：计算重定位目标地址；
9. `reserve_*` 系列 ： 为 U-Boot、malloc、FDT、栈等保留内存；
10. `setup_reloc` ：设置重定位参数 。
注：1和2是板级的钩子，U-Boot 通用框架声明了一些 `__weak` 空函数（可被平台覆盖），Rockchip 在自己的 `.c` 里再写同名函数，链接时覆盖 weak 默认实现；dram_init 成功之后，才有足够内存做代码重定位和后续工作，完整 U-Boot 里常只是 填 `gd->ram_size`；DDR 训练多在 SPL / rkbin / 厂商 loader，不是到这里才第一次“点亮 DDR”，第一次常在阶段一里面。

### 阶段四：后期初始化 board_init_r.c
```
void board_init_r(gd_t *new_gd, ulong dest_addr)
{
    if (initcall_run_list(init_sequence_r))
        hang();
    hang();   /* 正常不应到达 */
}
```
同样是init函数表：init_sequence_r，大致流程如下：
1. `initr_malloc`：堆内存；
2. `initr_of_live`：设备树；
3. `initr_dm`： 驱动模型完整初始化；
4. `board_init`：板级芯片片选等；
5. `initr_mmc` / `initr_nand`： 存储eMMC/NAND；
6. `console_init_r`：完整控制台；
7. `initr_net`：以太网（若启用）；
8. `board_late_init`：板级晚期 Rockchip logo、启动模式等。
初始化结束后进入run_main_loop:
```
static int run_main_loop(void)
{
    for (;;)
        main_loop();    /* 永不返回，除非 autoboot 失败后 retry */
    return 0;
}
```
console_init_f和console_init_r：一个flash阶段，只可以printf打印；一个ram阶段，搭完整控制台框架，可多设备、跟 env 绑定。

### 阶段五：主循环与命令行 
#### main.c
```
void main_loop(void)
{
    cli_init();
    run_preboot_environment_command();   /* 若有 preboot 环境变量 */
    s = bootdelay_process();             /* 读 bootdelay、bootcmd */
    autoboot_command(s);                 /* 自动执行 bootcmd */
    cli_loop();                          /* ★ 命令行停在这里 */
    panic("No CLI available");
}
```

#### 自动启动 autoboot.c
```
void autoboot_command(const char *s)
{
    if (stored_bootdelay != -1 && s && !abortboot(stored_bootdelay)) {
        run_command_list(s, -1, 0);      /* 执行 bootcmd */
    }
}
```
此处可以打断boot，进入命令行，打断bootcmd进入cli命令行。

#### 命令行停在哪
```
cli_loop()                    → cli.c
  └─ cli_simple_loop()        → cli_simple.c
       └─ cli_readline()       → cli_readline.c
            └─ getc()          ★ 阻塞等待串口输入
```
readline出现"=> 提示符"

### 阶段六：启动 Linux
bootcmd的个性化启动linux，根据实际需求进行修改。

## 通用总结
### 可复用的中段（各厂商大体一样）
完整 U-Boot 入口 `start.S` → C 运行时 → `board_init_f` → 重定位 → `board_init_r` → `main_loop` → `bootdelay`/`abortboot` → 执行 `bootcmd` 之前。

### 个性化两端
1. `start.S` 之前：BootROM / TPL / SPL / MiniLoader（以及 RK 的 DDR 二进制、部分平台的 ATF 等），把 U-Boot 送到可执行地址。
2. `bootcmd` 及之后：从哪取内核（分区 / 文件路径）、镜像格式（`boot.img` / `zImage`+dtb / FIT）、用哪条启动命令落到 Linux。

## RK3562-SP-EVM的个性化两端
###  通用start.s之前的前导链
 #### **Mask ROM —— 固化小引导**
	芯片内部固化的一小段程序：上电复位后 CPU 第一个跑它。
####  MiniLoaderAll.bin —— DDR 训练 + SPL 合体
	第一次启动DDR，把ddr变成主存后，将控制权限给SPL。
#### SPL-小uboot
	有自己的通用uboot 框架，主要是认出启动方式，读出FIT，解析FIT把相关解析文件放到对应地址。要求SPL要懂内存+懂FIT，体积必须小。

### 通用bootcmd后的linux内核引导
#### 启动流程
```
main_loop()
  → autoboot_command()
       → run_command_list("boot_android mmc 0; ...")
            → do_boot_android()
                 → android_bootloader_boot_flow()
                      ├─ 读 misc 分区 → 判断 normal/recovery/fastboot
                      ├─ android_image_load_by_partname("boot")
                      ├─ 组装 bootargs
                      └─ android_bootloader_boot_kernel()
                           → do_bootm_states()
                                → 跳转到 Linux entry（不再返回）
```
#### android_bootloader_boot_flow流程
```
int android_bootloader_boot_flow(struct blk_desc *dev_desc,
                                 unsigned long load_address)
{
    /* 1. 读 misc，确定启动模式 */
    mode = android_bootloader_load_and_clear_mode(...);
    /* 2. 从 boot/recovery 分区加载 boot.img */
    android_image_load_by_partname(dev_desc, boot_partname, &load_address);
    /* 3. 组装 command line，写入 bootargs 环境变量 */
    command_line = android_assemble_cmdline(...);
    env_update("bootargs", command_line);
    /* 4. 启动内核 */
    android_bootloader_boot_kernel(load_address);
}
```
#### android_bootloader_boot_kernel流程
调用do_bootm_states，完成如下内容：
1. 解析 Android boot.img 或 FIT；
```
    if (!ret && (states & BOOTM_STATE_FINDOS)) 
        ret = bootm_find_os(cmdtp, flag, argc, argv);//解析boot.img
    if (!ret && (states & BOOTM_STATE_FINDOTHER)) 
        ret = bootm_find_other(cmdtp, flag, argc, argv);//找dtb等
```
2. 加载 kernel、dtb、ramdisk 到指定内存；
```
    if (!ret && (states & BOOTM_STATE_LOADOS)) {
        ulong load_end;
        iflag = bootm_disable_interrupts();
        ret = bootm_load_os(images, &load_end, 0); //加载kernel
        if (ret == 0)
            lmb_reserve(&images->lmb, images->os.load,
                    (load_end - images->os.load));
        else if (ret && ret != BOOTM_ERR_OVERLAP)
            goto err;
        else if (ret == BOOTM_ERR_OVERLAP)
            ret = 0;
    }
```
3. 关闭 U-Boot 设备，跳转到内核入口。

```
if (!ret && (states & BOOTM_STATE_OS_GO))
        ret = boot_selected_os(argc, argv, BOOTM_STATE_OS_GO,
                images, boot_fn);
后续调用链：
BOOTM_STATE_OS_GO:
boot_selected_os(..., OS_GO, boot_fn) // bootm_os.c
└─ boot_fn(OS_GO, ...) → do_bootm_linux()
└─ boot_jump_linux() //跳转内核
```

## 正点原子IMX6ULL
 ### **通用start.s之前的前导链**
BootROM芯片厂商出厂的固化程序，按DSD表去写寄存器，配置时钟，DDR等，类比rk3562-evm的MaskROM的DDR训练。
### 通用bootcmd后的linux内核引导
```
board_init_r
  → run_main_loop
      → main_loop()                          【common/main.c】
          → bootdelay_process()              【common/autoboot.c】取出 bootcmd
          → autoboot_command(bootcmd)        【common/autoboot.c】
              → run_command_list(bootcmd)    【common/cli.c】
                  │  bootcmd = CONFIG_BOOTCOMMAND【include/configs/mx6ullevk.h】
                  ├─ run findfdt             定 fdt_file 名字
                  ├─ mmc dev / mmc rescan    【cmd/mmc.c】
                  ├─ run loadimage           【mx6ullevk.h】
                  │     └─ fatload mmc ... zImage
                  │           → zImage 进内存 loadaddr
                  │           【cmd/fat.c → fs/fs.c】
                  │
                  └─ run mmcboot             【mx6ullevk.h】
                        ├─ run mmcargs
                        │     └─ setenv bootargs（串口 / root=...）
                        ├─ run loadfdt
                        │     └─ fatload mmc ... dtb
                        │           → dtb 进内存 fdt_addr
                        │           【cmd/fat.c → fs/fs.c】
                        └─ bootz ${loadaddr} - ${fdt_addr}
                              → do_bootz()       【cmd/bootm.c】，类似rk3562的挂内核
                                    ├─ bootz_start()
                                    │     └─ 认 zImage，记下内核 / dtb 地址
                                    └─ do_bootm_states(OS_PREP | OS_GO)
                                          → do_bootm_linux()   【bootm.c】
                                                ├─ boot_prep_linux()
                                                │     └─ 准备 bootargs / dtb
                                                └─ boot_jump_linux()
                                                      └─ kernel_entry()
```
bootcmd的执行表`mx6ullevk.h`
```
#define CONFIG_BOOTCOMMAND \
       "run findfdt;" \
       "mmc dev ${mmcdev};" \
       "mmc dev ${mmcdev}; if mmc rescan; then " \
           "if run loadbootscript; then " \
               "run bootscript; " \
           "else " \
               "if run loadimage; then " \ /*加载内核zlmage*/
                   "run mmcboot; " \   /*加载设备树*/
               "else run netboot; " \
               "fi; " \
           "fi; " \
       "else run netboot; fi"
#endif
```
>>>>>>> 628c4ca1e6609fabb1021467ee8798a27e29b2b0
