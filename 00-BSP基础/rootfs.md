<<<<<<< HEAD
# rootfs

> 相关：[[启动链]] · [[uboot]] · [[kernel]] · [[README]]

## 0. 定位与源码地图

本篇以 **BusyBox + Buildroot** 为主：内核 `exec` 用户态 `init` 之后，rootfs 里的 `/sbin/init`（通常是 BusyBox）作为 **PID 1** 启动服务、拉起登录/业务，组成板子每次上电运行的用户态环境。

```text
Buildroot（PC 上构建）
  │ 编译 BusyBox、装包、拷配置/脚本、打镜像
  ▼
rootfs 镜像（ext4 / squashfs …）
  │ 烧录 / 挂载
  ▼
板子上的 /
  ├── /sbin/init        ← BusyBox 开机后的第一个程序（PID 1）
  ├── /etc/inittab
  ├── /etc/init.d/rcS + S??*
  └── ...
```

### 版本与配置锚点

- Buildroot：**2021.11**，SDK 目录 `buildroot/`
- 当前板级配置：`device/rockchip/rk3562/hzhy_rk3562_sp_defconfig`
  - `RK_BUILDROOT_BASE_CFG="hzhy_rk3562_sp"`
  - 默认 Buildroot 配置：`buildroot/configs/rockchip_hzhy_rk3562_sp_defconfig`
  - 工作项目配置：`buildroot/configs/rockchip_kx_rk3562_sp_defconfig`（额外带 `ctu-overlay`）
- 当前默认 overlay：`board/rockchip/common/base` + `board/rockchip/rk3562/sp-overlay`；`kx` 配置还包含 `board/rockchip/rk3562/ctu-overlay`

### 源码/文件地图

| 路径 | 职责 |
|------|------|
| `buildroot/configs/rockchip_<board>_defconfig` | 整包选型：工具链、BusyBox、包、overlay、post-build、根文件系统格式等 |
| `buildroot/board/rockchip/common/base/` | 公共 base（如 `busybox.fragment`、基础 initscripts 等） |
| `buildroot/board/rockchip/rk3562/sp-overlay/` | 板级 overlay：`/etc/init.d/S??*`、配置、测试脚本等 |
| `buildroot/board/rockchip/rk3562/ctu-overlay/` | 工作项目覆盖层（如 `S03ctu-mount` 等，按实际配置生效） |
| `buildroot/package/` | 包定义：`Config.in`、`.mk`（Buildroot package infra） |
| `buildroot/fs/` | 文件系统镜像生成逻辑（ext4/squashfs/initramfs 等） |
| `buildroot/output/<cfg>/target/` | `TARGET_DIR`：最终 rootfs 目录树；`images/` 是生成镜像 |
| `device/rockchip/common/scripts/mk-rootfs.sh`、`mk-buildroot.sh` | SDK 的 rootfs 构建/镜像打包入口 |
| `buildroot/board/rockchip/common/post-build.sh` | post-build 脚本（`BR2_ROOTFS_POST_BUILD_SCRIPT`） |

---

## 1. 用户态启动全貌

### 1.1 从内核 `exec` 到 BusyBox `init`

```text
kernel_init → run_init_process("/sbin/init")
  → kernel_execve("/sbin/init")
  → BusyBox 启动，按 argv[0] 名识别为 applet "init"
  → init_main(argc, argv)              // init/init.c
       sigprocmask 屏蔽/延后一批信号
       getpid() == 1 ? 否则 die("must be run as PID 1")
       console_init / set_sane_term / chdir("/") / setsid / 环境变量
       打印 "init started: ..."
       单用户参数 → new_init_action(RESPAWN, shell)
       否则 parse_inittab()             // 读 /etc/inittab，建 action 链表
       run_actions(SYSINIT)             // 包含 rcS
       run_actions(WAIT) / run_actions(ONCE)
       while (1):
         run_actions(RESPAWN | ASKFIRST)
         check_delayed_sigs + waitpid 回收子进程
         必要的话重启 respawn 项
         sleep1()
```

串口可见 `Run /sbin/init as init process` 后进入这段。

### 1.2 `/etc/inittab` 行格式

格式：`[id]:[runlevels]:[action]:[process]`

| 字段 | BusyBox 含义 |
|------|----------------|
| `id` | 终端节点（空 = 默认 console；`ttyS0` → `/dev/ttyS0`） |
| `runlevels` | **忽略**（BusyBox init 没有 SysV runlevel） |
| `action` | `sysinit` / `wait` / `once` / `respawn` / `askfirst` / `shutdown` 等，决定运行时机和是否等待/重启 |
| `process` | 要执行的命令行 |

典型项：

```text
::sysinit:/bin/mount -t proc proc /proc
::sysinit:/bin/mount -a
::sysinit:/etc/init.d/rcS
::respawn:/sbin/getty -L ttyFIQ0 115200 vt100
::shutdown:/etc/init.d/rcK
::shutdown:/bin/umount -a -r
```

### 1.3 action 语义与执行顺序

| action | 什么时候跑 | 是否等待 / 是否重生 |
|--------|------------|----------------------|
| `sysinit` | 初始化阶段，最先 | 等子进程结束 |
| `wait` | sysinit 完成后 | 等子进程结束 |
| `once` | 之后执行一次 | 不等 / 不重生 |
| `respawn` | 主循环中持续保活 | 不等待；进程退出后重新拉起 |
| `askfirst` | 主循环中，类似 respawn | 首次需用户确认（如按回车） |
| `shutdown` | 关机时 | 执行关机动作 |

`run_actions(SYSINIT)` 等一次性动作会 fork/vfork + exec 并等子进程结束；`RESPAWN`/`ASKFIRST` 只在对应 pid 为 0 时启动，不等待，退出后由主循环 `waitpid` 收尸并标记为需要重启。

### 1.4 `rcS` 与 `S??` 服务脚本

- `/etc/init.d/rcS` 负责遍历 `/etc/init.d/S??*`，按**文件名字典序**启动：`S00`、`S03`、`S49`、`S99`。
- 只匹配 `S` + 两位序号 + 名字；两位序号决定先后，后续数字留给扩展。
- 关机时 `rcK` 反向对 `S??` 调 `stop`（或对应停止参数）。
- 工作项目例子：
  - `buildroot/board/rockchip/rk3562/ctu-overlay/etc/init.d/S03ctu-mount`（分区/挂载初始化）
  - `buildroot/package/weston/S49weston`（UI/合成器服务）
  - 也可以个性化写脚本，用于喂狗、启动业务、拉起开机自检等。

### 1.5 制作物 ↔ 启动阶段对照

| 镜像里有 | 启动时对应 |
|----------|------------|
| `/sbin/init`（BusyBox） | 内核 `run_init_process("/sbin/init")` → `init_main` |
| `/etc/inittab` | `parse_inittab()` 建 action 列表 → `SYSINIT` |
| `/etc/init.d/rcS` + `S??*` | 按序号执行开机服务 |
| getty `respawn` 项 | 主循环保活登录/串口终端 |
| `::shutdown:` 项 + `rcK` | 关机脚本、卸载文件系统 |

---

## 2. 关键机制

### 2.1 PID 1 与信号/子进程

- `init` 必须是 PID 1（`getpid() != 1` 直接退出）；PID 1 由内核特殊对待：不能被普通信号随意杀死，收到未处理信号有特殊行为。
- BusyBox init 先屏蔽一批需要延后处理的信号，在主循环里 `check_delayed_sigs` 处理重启动/关机等请求（如 SIGTERM、SIGINT 等）。
- 主循环用 `waitpid(-1, ..., WNOHANG)` 回收退出子进程，`mark_terminated()` 把 `RESPAWN` 项标记为需要重启。
- 因此：**服务异常退出能否自动拉起，取决于 inittab 里是 `respawn`/`askfirst` 还是 `once`/`sysinit`**。

### 2.2 BusyBox：多呼二进制与配置

- BusyBox 编出一个多调用（multi-call）ELF：`/bin/busybox`，再按 applet 建 `/bin/sh`、`/sbin/init`、`/bin/ls` 等软链；执行时根据 `argv[0]` 或参数识别 applet。
- 交叉编译注意：必须用与目标架构/工具链匹配的编译器；可选静态链接（`CONFIG_STATIC=y`），动态链接则目标 rootfs 必须有对应 libc/loader。
- **必须打开 `CONFIG_INIT`**，否则不会生成 `/sbin/init`，内核 exec 会失败。
- `make CONFIG_PREFIX=/path/to/rootfs install` 会安装 busybox 并按配置建 applet 软链。
- 常用 applet：`init`、`sh`、`mount`、`mdev`、`getty`、`ls`、`cat`、`ifconfig`/`ip` 等；设备节点可由 devtmpfs/mdev 等机制管理。
- Buildroot 支持修改 BusyBox 配置：`busybox-menuconfig`、`busybox-rebuild`，或在板级 `busybox.fragment` 中固化了片段配置。

### 2.3 Buildroot：TARGET_DIR / packag / overlay / 镜像

```text
Buildroot make
  ├─ 准备工具链、HOST_DIR、STAGING_DIR
  ├─ 按 defconfig 选择包，解压/编译各 package
  ├─ BusyBox: make CONFIG_PREFIX=$(TARGET_DIR) install
  ├─ 安装其它包到 TARGET_DIR
  ├─ 拷入 skeleton + BR2_ROOTFS_OVERLAY（后面的 overlay 覆盖前面的同名文件）
  ├─ 运行 post-build 脚本（如 board/rockchip/common/post-build.sh）
  └─ 按 BR2_TARGET_ROOTFS_* 配置生成 ext4 / squashfs / initramfs / tar 等镜像
```

几个要点：

- `TARGET_DIR`（`buildroot/output/<cfg>/target`）是 **rootfs 目录树**；`images/` 是最终镜像；不要混淆“改 target 目录”与“改源码/overlay/package”（重新构建可能覆盖）。
- 添加/修改一个包：看 `package/<pkg>/Config.in`、`<pkg>.mk`（autotools/cmake/generic 等 infra），在 defconfig 或 menuconfig 里选上；单包重编可用 `<pkg>-rebuild`。
- Overlay：`BR2_ROOTFS_OVERLAY` 空格分隔多个目录，按顺序覆盖；当前 `sp-overlay` 覆盖 `common/base`，`kx` 配置里 `ctu-overlay` 再覆盖前面的内容。
- post-build：`BR2_ROOTFS_POST_BUILD_SCRIPT="board/rockchip/common/post-build.sh"`，可在打包前统一改权限、生成版本文件、裁剪文件等。
- 文件系统格式与分区：ext4/squashfs/initramfs 等按配置生成；rootfs 分区在 parameter/分区表里定义（当前板级参数里有 `rootfs:grow`），挂载参数由内核 `root=`/`rootfstype=`/`rootwait` 指定。
- 可复现构建：记录 defconfig、overlay、post-build、工具链/包版本；避免手工改 `output/` 下生成物作为最终交付。

### 2.4 内核与 rootfs 的接口

- 内核侧：`root=`/`rootwait`/`rootfstype=` 决定挂哪个块设备/文件系统；`init=`/`rdinit=` 决定执行哪个用户态 init（默认尝试 `/sbin/init` 等）。详见 [[kernel]] 第 4 节。
- rootfs 侧：`/sbin/init` 必须存在且可执行；动态链接时还需要正确的 ELF interpreter（如 `/lib/ld-linux-aarch64.so.1`）和所需 `.so`；`/proc`、`/sys`、`/dev` 等通常由 inittab/rcS 尽早挂载。
- initramfs/ramdisk：如果使用 initramfs，内核先执行 ramdisk 里的 `rdinit`，再由它挂真正的根文件系统或 switch_root；本 SDK 默认以块设备 rootfs 为主。

---

## 3. SDK 构建链与修改入口

### 3.1 实际构建链

```text
device/rockchip/rk3562/hzhy_rk3562_sp_defconfig
  RK_BUILDROOT_BASE_CFG="hzhy_rk3562_sp"
        ↓
./build.sh rootfs
  → device/rockchip/common/scripts/mk-rootfs.sh
  → mk-buildroot.sh <cfg>
  → buildroot/configs/rockchip_hzhy_rk3562_sp_defconfig（按配置展开）
  → buildroot/output/<cfg>/target/  (TARGET_DIR)
  → rootfs 镜像（ext4 等）+ SDK 打包
```

> 工作项目若切到 `kx` 配置：`RK_BUILDROOT_BASE_CFG` 对应 `rockchip_kx_rk3562_sp_defconfig`，其 overlay 额外包含 `board/rockchip/rk3562/ctu-overlay`；以实际 device 配置和构建日志选中的 config 为准。

### 3.2 常见修改入口

| 想改什么 | 改哪里 | 说明 |
|----------|--------|------|
| init / applet 选择 | BusyBox menuconfig / `board/rockchip/common/base/busybox.fragment` | 改完需重编 BusyBox/rootfs |
| 早期 sysinit 动作 | inittab（base/package 或 overlay 覆盖） | 注意伪造 inittab 会改变挂载/主机名/rcS 顺序 |
| 开机服务 | overlay 的 `/etc/init.d/S??*`，如 `S03ctu-mount`、`S49weston` | 两位序号 + 名字决定字典序；脚本要有可执行权限和正确 shebang |
| 文件内容/默认配置 | `board/rockchip/rk3562/sp-overlay`、`ctu-overlay`（或 `BR2_ROOTFS_OVERLAY` 指向目录） | overlay 后写覆盖先写；工作项目优先放项目 overlay |
| 整包选型/新增软件包 | `buildroot/configs/rockchip_<board>_defconfig`、`package/<pkg>/` | `make menuconfig` 看依赖；避免手改 `output/` 下生成物 |
| 包/镜像后处理 | `BR2_ROOTFS_POST_BUILD_SCRIPT`（`board/rockchip/common/post-build.sh`） | 版本号文件、权限、清理等 |
| 根文件系统格式/大小 | Buildroot fs 配置、parameter 分区表 | 与 `root=`/`rootfstype=`/分区大小一起改 |
| 只重编 BusyBox | 在对应 Buildroot 配置/out 环境执行 `make busybox-menuconfig`、`make busybox-rebuild` | 需先选对 defconfig / output 目录 |

### 3.3 做完自检

```bash
ls -l  buildroot/output/<cfg>/target/sbin/init   # 期望链接到 busybox
cat    buildroot/output/<cfg>/target/etc/inittab
ls     buildroot/output/<cfg>/target/etc/init.d/
# 确认 overlay 已覆盖、服务脚本可执行
ls -l  buildroot/output/<cfg>/target/etc/init.d/S*
```

上板串口检查：内核出现 `Run /sbin/init as init process` 后，看 `init started`、`S??` 服务日志、登录提示/业务进程是否起来。

---

## 4. 最小可启动 rootfs

### 4.1 只用 BusyBox 源码手搓（理解组成）

```text
1. 交叉编译 BusyBox：
   make menuconfig           # 打开 Init→init；设置 Cross Compiler prefix；按需 CONFIG_STATIC
   make -j$(nproc)
2. 安装到目录：
   make CONFIG_PREFIX=/tmp/myroot install
   → /bin/busybox + /sbin/init、/bin/sh … 软链
3. 补齐 rootfs 目录与配置：
   /etc /proc /sys /dev /tmp /root
   /etc/inittab（sysinit + getty respawn）
   /etc/init.d/rcS（挂 proc/sys、mdev 等）
   passwd/hostname
   动态链接时拷入 libc/loader 和所需 .so；或编译时选静态
4. mkfs.ext4 / 打成镜像烧录
```

### 4.2 BusyBox 之外的必需项

| 需要 | 作用 | 缺失表现 |
|------|------|----------|
| `/sbin/init`（可执行、正确架构） | PID 1 入口 | `No working init found` / panic |
| `/etc/inittab` | init 任务清单 | 无 inittab 会走默认动作，服务/终端可能不符合预期 |
| `/etc/init.d/rcS` + `S??*` | 开机服务 | 服务不启动 |
| `/proc` `/sys` `/dev` 及挂载脚本 | 内核/设备信息与设备访问 | 驱动/工具异常、无终端 |
| 动态库/ELF interpreter（动态链接时） | 运行 ELF | `not found` / 解释器错误 / 缺 `.so` |
| passwd / hostname / getty 配置 | 登录、主机名 | 无法登录或主机名异常 |
| mdev/udev 或 devtmpfs | 设备节点 | `/dev/console`、串口等缺失 |

---

## 5. 调试与失败路径

| 现象 | 常见原因 | 怎么查 |
|------|----------|--------|
| `No working init found` / 内核 panic | rootfs 里无 `/sbin/init`、路径错、权限不可执行、架构不对、动态库/interpreter 缺失、rootfs 挂错分区 | 看内核 `Run ... as init process` 日志；宿主机 `ls -l target/sbin/init`、`file`、`readelf -l` 看 interpreter；确认 rootfs 镜像/分区与 `root=` |
| `Attempted to kill init!` / init 起动后很快退出 | init 程序崩溃/找不到库/脚本立即 exit；PID1 退出触发内核 panic | 看 init 之前日志、动态库；临时用静态 busybox 或 `init=/bin/sh` 验证；检查 inittab/rcS 是否让 PID1 异常退出 |
| 开机脚本没执行 / 服务不启动 | `S??` 命名不是两位数字/可执行权限/shell 解释器缺失/CRLF 换行/rcS 没调用 | 板上 `ls -l /etc/init.d/`、`sh -x /etc/init.d/S??`、`cat /etc/inittab`、`mount`；宿主机检查 target 与 overlay 是否覆盖 |
| 动态程序运行报 `not found` / `error while loading shared libraries` | 工具链 libc 与 rootfs 不匹配、`.so` 没拷、路径不对 | `file`、`readelf -l`（INTERP）、`ls /lib`；确认交叉工具链 sysroot 和 rootfs 库一致 |
| 改了配置/overlay 但板上没变化 | 改到了错误配置/out 目录、defconfig 没被选中、overlay 顺序被覆盖、没重打镜像 | 看构建日志实际用的 config/TARGET_DIR；`cat buildroot/output/<cfg>/.config`；确认新镜像已烧录 |
| rootfs 挂载失败 / 只读异常 | 分区大小/格式/root= 参数、挂载选项、overlayfs 配置 | 转 [[kernel]] 4.4；板上看 `/proc/cmdline`、`mount`、`df` |
| 串口登录后无 shell / 服务进程反复重启 | getty respawn 配置、inittab action、串口设备名 | 看 `/etc/inittab`、`ps`、进程退出码；确认 `ttyFIQ0`/实际 console 名 |

常用命令：板上 `cat /proc/cmdline`、`mount`、`df -h`、`dmesg`、`ls -l /sbin/init /bin/busybox`、`busybox --list`、`ps`；宿主机看 `buildroot/output/<cfg>/{.config,build,target,images}`、`make V=1 busybox-rebuild`。

---

## 6. 面试速答 / 自测

### 6.1 30 秒口述卡

Buildroot 在 PC 上根据 `rockchip_<board>_defconfig` 选包、编译 BusyBox 和用户态程序，安装到 `TARGET_DIR`，再叠加 skeleton/overlay、执行 post-build、打成 rootfs 镜像。板上内核挂到 rootfs 后 `exec /sbin/init`，BusyBox 以 `argv[0]` 识别为 `init` 进入 `init_main`：检查 PID1、初始化 console/工作目录/信号，解析 `/etc/inittab` 建 action 列表，先 `sysinit`（挂 proc/sys、跑 `rcS`/`S??`），再进入 `respawn`/`waitpid` 主循环；`S??` 按两位序号字典序启动服务，关机走 `rcK`。常见问题分三层：内核没找到 init（`No working init found`）、init/动态库/脚本本身问题、服务配置与 overlay/构建选型问题。

### 6.2 自测题

- BusyBox `/sbin/init` 和 `systemd` 作为 PID 1 的核心区别是什么？BusyBox 的 `inittab` 各字段含义？
- `sysinit`、`wait`、`once`、`respawn`、`askfirst`、`shutdown` 分别什么时候执行、是否等待、是否重生？
- `/etc/init.d/rcS` 和 `S??` 脚本的启动顺序谁决定？怎么新增一个开机服务并保证它拿到必要环境/目录？
- Buildroot 的 `TARGET_DIR`、`BR2_ROOTFS_OVERLAY`、post-build、最终镜像之间是什么关系？
- 要给 rootfs 加一个包/改 BusyBox 配置/只在板级覆盖一个文件，分别改哪里？怎么只重编 BusyBox？
- 动态链接的 busybox 拷到板子上报 `not found`，你怎么查？静态链接和动态链接各有什么取舍？
- 最小可启动 rootfs 需要哪些东西？缺 `/sbin/init`、缺解释器、缺 `/proc`、缺 `/dev/console` 分别会怎样？
- 内核 `root=`、`rootwait`、`init=`、`rdinit=` 和 rootfs 的 `/sbin/init` 是怎么衔接的？`No working init found` 怎么排查？
- 上板后服务没起来，你的排查顺序是什么？如何区分“构建/overlay 没生效”和“板上脚本执行失败”？
- 如果要让 rootfs 可复现/可升级，配置、overlay、post-build 和最终镜像应该怎么管理？
=======
> 相关：[[启动链]] · [[kernel]] · [[uboot]] · [[README]]

# rootfs

注：本篇笔记只是在BusyBox + Buildroot基础上进行讲解
## BusyBox，Buildroot和rootfs的关系
Buildroot 造出 rootfs；BusyBox 住在 rootfs 里，负责开机后当 pid 1。
```
Buildroot（PC 上构建）
    │  编译 BusyBox、拷贝配置/脚本、打包
    ▼
rootfs 镜像（ext4 / squashfs / tar…）
    │  烧录 / 挂载
    ▼
板子上的 /
    ├── /sbin/init   ← BusyBox 开机后的第一个程序
    ├── /etc/inittab
    ├── /etc/init.d/rcS
    └── …
```

## 阶段一： 开机用户态的起点：/sbin/init
```
kernel_execve("/sbin/init")
  → busybox 启动
  → 识别 applet 名 "init"
  → init_main(argc, argv)     // 用户态真正入口，init.c里面
```

## 阶段二：init_main 主流程
```
int init_main(int argc, char **argv)
{
    /* 屏蔽一批信号，延后处理（CAD / halt / reboot / CHLD…） */
    sigprocmask(SIG_BLOCK, &G.delayed_sigset, NULL)
    if (getpid() != 1)
        die("must be run as PID 1");   // 内核约定：init 必须是 1 号进程
    console_init();
    set_sane_term();
    xchdir("/");
    setsid();
    /* PATH / SHELL / USER 等环境 */
    message(..., "init started: %s", bb_banner)
    if (单用户模式参数)
        new_init_action(RESPAWN, shell, ...);
    else
       parse_inittab();                // ★ 读 /etc/inittab，init 的任务清单
    /* 一次性阶段 */
    run_actions(SYSINIT);              // 含 rcS ，开机服务总开关脚本
    run_actions(WAIT)
    run_actions(ONCE);
    while (1) {
        run_actions(RESPAWN | ASKFIRST);
        /* 等信号、收尸、必要时重启 respawn 进程 */
        check_delayed_sigs(...);
        waitpid(...);
        sleep1();
    }
```
## 阶段三：解析 /etc/inittab
```
::sysinit:/bin/mount -t proc proc /proc
::sysinit:/bin/mount -o remount,rw /
::sysinit:/bin/mkdir -p /dev/pts /dev/shm
::sysinit:/bin/mount -a
::sysinit:/bin/mkdir -p /run/lock/subsys
::sysinit:/sbin/swapon -a
null::sysinit:/bin/ln -sf /proc/self/fd /dev/fd
null::sysinit:/bin/ln -sf /proc/self/fd/0 /dev/stdin
null::sysinit:/bin/ln -sf /proc/self/fd/1 /dev/stdout
null::sysinit:/bin/ln -sf /proc/self/fd/2 /dev/stderr
::sysinit:/bin/hostname -F /etc/hostname
# now run any rc scripts
::sysinit:/etc/init.d/rcS
......
```
行格式：[id]:[runlevels]:[action]:[process]
| 字段 | BusyBox 含义 |
|------|----------------|
| `id` | 终端节点（空 = 默认 console；`ttyS0` → `/dev/ttyS0`） |
| `runlevels` | **忽略**（BusyBox init **无 SysV runlevel**） |
| `action` | `sysinit` / `wait` / `once` / `respawn` / `askfirst` / `shutdown` /| 开机阶段的先后顺序
| `process` | 要执行的命令行 |
注：如果没有inittab的话，会有一套默认动作执行
## 阶段四：run_actions(SYSINIT) 跑通 sysinit
```
static void run_actions(int action_type)
{
    for (a = G.init_action_list; a; a = a->next) {
        if (!(a->action_type & action_type))
            continue;
        if (a->action_type & (SYSINIT | WAIT | ONCE | ...)) {
            pid_t pid = run(a);           /* fork/vfork + 子进程 exec */
            if (a->action_type & (SYSINIT | WAIT | ...))
                waitfor(pid);             /* SYSINIT：等子进程结束 */
        }
        /* RESPAWN/ASKFIRST：只在 pid==0 时启动，不等待 */
    }
}
```
## 阶段五：rcS 按序号执行 init.d
只匹配Sxx（两位序号+名字），启动顺序根据字典序来排：`S00` `S03` `S49` `S99`
在本项目中，建立分区文件的脚本：buildroot/board/rockchip/rk3562/ctu-overlay/etc/init.d/S03ctu-mount等。UI合成器的有buildroot/package/weston/S49weston。都是两位序号+名字。也可以个性化编写脚本，跑系统喂狗或者开机软件等

## 阶段六：主循环 respawn / 关机 shutdown
### 主循环
```
while (1) {
    run_actions(RESPAWN | ASKFIRST);
    check_delayed_sigs(NULL);
    while ((wpid = waitpid(-1, NULL, WNOHANG)) > 0) {
        a = mark_terminated(wpid);  /* RESPAWN 项 pid 置 0 → 下次再 run */
    }
    sleep1();
}
```
### 关机
```
::shutdown:/etc/init.d/rcK
::shutdown:/sbin/swapoff -a
::shutdown:/bin/umount -a -r
```
rcK 反向对 S?? 调 `stop`

## Rootfs 的制作

注：制作在 PC 上完成；启动是板子每次上电跑已经做好的文件。二者别混。

### 制作视角：三者关系
Buildroot 造出 rootfs；BusyBox 被编进 rootfs，板上当 `/sbin/init`（pid 1）。
```
BusyBox 源码 ──make──► busybox ELF + /bin/ls、/sbin/init … 链接
                              │
                              ▼  装进某个目录（CONFIG_PREFIX / TARGET_DIR）
其余材料（skeleton、inittab、libc、overlay…）──► 完整 rootfs 树
                              │
                              ▼  mkfs / Buildroot 打镜像
                         rootfs.img（可烧录）
```

### 通用：只用 BusyBox 源码怎么编
```
cd busybox-x.y.z
make menuconfig          # 打开 Init→init；交叉编译设 Cross Compiler prefix
make -j$(nproc)          # 编出一个多呼 ELF
mkdir -p /tmp/myroot
make CONFIG_PREFIX=/tmp/myroot install
```
`make install` 会：
1. 把 `busybox` 拷进 CONFIG_PREFIX（常见 `/bin/busybox`）
2. 按 .config 建 `/sbin/init`、`/bin/sh`、`/bin/ls`… 链接指向它

交叉编译注意：
- 必须用板子同架构工具链，别用宿主机 gcc 直接编目标程序
- 可选 `CONFIG_STATIC=y` 静态链接（可不依赖目标机 libc，体积更大）
- 没开 `CONFIG_INIT` → 没有 `/sbin/init`，内核 exec 后起不来

### 凑齐可启动 rootfs（BusyBox alone 不够）
此时 `/tmp/myroot` 只有 BusyBox 那一层。还要：
| 需要 | 作用 |
|------|------|
| `/etc` `/proc` `/sys` `/dev` `/tmp`… | 挂载点与配置落点 |
| `/etc/inittab` | init 任务清单 |
| `/etc/init.d/rcS` + `S??*` | 开机脚本 |
| passwd / hostname | 登录、主机名 |
| 动态库（非静态时） | 否则一 exec 就缺 .so |
| 设备节点或 mdev/udev | console / 串口 |

手搓示意：
```
ROOT=/tmp/myroot
# 已 make CONFIG_PREFIX=$ROOT install
mkdir -p $ROOT/{etc/init.d,proc,sys,dev,tmp,root}
# 放入 inittab（含 sysinit + getty respawn）、简易 rcS
# 动态链接则拷 .so 到 $ROOT/lib
# 再 mkfs.ext4 / 打包成镜像烧进去
```

### Buildroot 怎么自动做上面这些
产品不天天手敲 CONFIG_PREFIX，Buildroot 内部等价：
```
Buildroot make
  ├─ 准备 TARGET_DIR（= 即将成为 rootfs 的目录树）
  ├─ 解压/配置 BusyBox
  ├─ CROSS_COMPILE=… make
  ├─ make CONFIG_PREFIX=$(TARGET_DIR) install
  ├─ 再装 inittab、initscripts、其它包、overlay
  └─ 按配置打成 ext4 / squashfs …
```
只重编 BusyBox：
```
cd buildroot
make busybox-menuconfig
make busybox-rebuild
```

### 本 SDK
```
./build.sh rootfs
  → mk-rootfs.sh
  → mk-buildroot.sh rockchip_kx_rk3562_sp
  → output/.../target/（TARGET_DIR）→ rootfs.img
```
Overlay（后写覆盖先写）：
```
BR2_ROOTFS_OVERLAY="board/rockchip/common/base
                     board/rockchip/rk3562/sp-overlay
                     board/rockchip/rk3562/ctu-overlay"
```

| 想改 | 改哪里 |
|------|--------|
| init / applet | busybox menuconfig / busybox 配置 |
| 早期启动动作 | package/busybox/inittab |
| 开机服务 | overlay 或 package 的 `S??*`（如 S03ctu-mount、S49weston） |
| 整包选型 | rockchip_kx_rk3562_sp_defconfig |

### 做完自检
```
ls -l …/target/sbin/init     # 期望指向 busybox
cat  …/target/etc/inittab
ls   …/target/etc/init.d/
```

### 做出来的文件 ↔ 启动阶段
| 镜像里有                       | 启动时                           |
| -------------------------- | ----------------------------- |
| `/sbin/init`（BusyBox）      | 阶段一 init_main                 |
| `/etc/inittab`             | 阶段二/三 parse_inittab → SYSINIT |
| `/etc/init.d/rcS` + `S??*` | 阶段四/五 按序号起服务                  |
| getty respawn              | 阶段六 主循环保活登录                   |

>>>>>>> 628c4ca1e6609fabb1021467ee8798a27e29b2b0
