# 面试深挖题库｜RK3562 验签核外挂移植与 Oops

> 相关：[[OOPS和PANIC排查]] · [[移植多媒体总览]] · [[drm框架移植]] · [[ALSA框架移植]] · [[cam框架移植]] · [[移植与写驱动]] · [[SMIOS-RK3562J]] · [[README]]

配套简历：`陈张进-Linux_BSP工程师-简历.md`  
场景：国网智慧能源单元，主控 RK3562，现网运行内核 **`5.10.198 #236`**（`uname -r` = `5.10.198`；`uname -v` = `#236 SMP PREEMPT Mon Jul 27 16:58:18 CST 2026`；`#236` 是构建号 / ABI 基准，不是版本号；验签、不可整包换核）。驱动基于 SDK Rockchip 源码（原始参考树 `5.10.226` 仅作代码来源备注），**编译与 ABI 对齐以现网 `5.10.198 #236` 为基准**（头文件布局、结构体偏移、导出符号、vermagic）。显示 / 音频 / 摄像头在现网被裁掉（`# CONFIG_DRM` / `SOUND` / `MEDIA_SUPPORT is not set`），用 **可换 DTB + OOT `.ko`** 打通。

**口述结构（每题都用这个）：** 约束 → 现象 → 日志/Call Trace → 根因 → 改法 → 怎么验证 → 局限（可选）。

**必须能脱口而出的数字：**

| 项 | 值 |
|----|-----|
| 现网运行 | `uname -r` = `5.10.198`；`uname -v` = `#236 SMP PREEMPT Mon Jul 27 16:58:18 CST 2026`；`#236` = 构建号/ABI 基准 |
| 驱动源码基线 | SDK Rockchip 源码（原始参考树 `5.10.226`，仅来源备注）；ABI 按现网 `5.10.198 #236` 对齐 |
| canary | 现网 `TSK_STACK_CANARY=1192`；本地 tree 常算出 `1208` |
| CMA | 默认约 32MB DMA-CMA；`cma_alloc` **未导出**给模块 |
| `MAX_ORDER` | `#236` 为 11 → buddy 单次最大约 **4MB** |
| 一帧 | 2592×1944 NV12 ≈ **8MB**（约 1853 pages） |
| 显示 | VOP2 + LVDS **1280×800**，`/dev/dri/card0` |
| 音频 | SAI0 → RK809 → 外置功放，`Playback Path=SPK_HP`，PA=`GPIO3_C6` |

---

## 0. 开场总述（1 分钟版，先背熟）

> 项目是国网智慧能源单元，RK3562，量产内核验签不能换核。现网 Image 把 DRM、SOUND、MEDIA 都裁掉了，但产品又要显示、喇叭和摄像头。我的做法是：单独升级 DTB 恢复节点，再以外挂模块把子系统补回来。难点不在“点亮”，而在 **驱动源码基于 SDK 树，但必须按现网 5.10.198 #236 的 ABI 重新对齐后才能挂到现网核上**：vermagic、缺导出符号、`task_struct` 等结构体布局不一致，会导致 `Unknown symbol` 或 Oops。我用串口日志看 `pc`/`lr`/`Comm`/`Modules linked in`，区分缺依赖、ABI 错误和驱动错误路径，再在 OOT 副本里做最小补丁，而不是改验签 Image。

---

## 0.5 框架调用链（贴仓库代码，面试必背）

> 上一版问答偏「现象 + 根因」。面试官若问「调用链怎么走的」，按下面几条答，函数名与仓库路径一致。

### 链 A：DRM 关 fd → `put_pid` Oops

**框架路径（正常）：**

```text
用户态 close(/dev/dri/card0) / modetest 退出
  → VFS → drm_release()                    [drm_file.c]
    → drm_close_helper()
      → drm_file_free()
        → … fb/gem/prime 释放 …
        → put_pid(file->pid)               ← 炸点
        → kfree(file)
```

**open 侧本应写入 pid（OOT 已改掉）：**

```text
open → drm_open → drm_file_alloc()
  原逻辑：file->pid = get_pid(task_pid(current));  // 内联读 task_struct
  OOT：  file->pid = NULL;                         // kx/移植/drm/drm/drm_file.c
```

**仓库代码：**

```165:171:kx/移植/drm/drm/drm_file.c
	/*
	 * OOT: task_pid() is inlined against build-time task_struct layout.
	 * Vendor running kernel (#236) may differ → garbage file->pid →
	 * put_pid() oops on drm_release (seen with modetest -c).
	 * Skip pid tracking; only used for debugfs/logging.
	 */
	file->pid = NULL;
```

```300:303:kx/移植/drm/drm/drm_file.c
	WARN_ON(!list_empty(&file->event_list));

	put_pid(file->pid);
	kfree(file);
```

**口述一句：**  
`task_pid()` 是按编译期 `task_struct` 布局内联的；头文件是 226、核是 `#236` 时，open 存进垃圾 pid，close 在 `drm_file_free` → `put_pid` 炸。日志栈就是 `drm_release` → `put_pid`。

---

### 链 B：ALSA 关 control/pcm → 同源 `put_pid`

**control：**

```text
amixer 退出 close(/dev/snd/controlC0)
  → snd_ctl_release()                 [sound/core/control.c]
    → … 清 owner / event 队列 …
    → put_pid(ctl->pid)               ← 炸点（OOT 改为 open 时 ctl->pid=NULL）
```

```72:78:kx/移植/snd/sound/core/control.c
	/*
	 * OOT: task_pid() is inlined against build-time task_struct layout.
	 * Vendor running kernel (#236) may differ → garbage ctl->pid →
	 * put_pid() oops on snd_ctl_release (seen with amixer).
	 * Skip pid tracking; only used for owner/debug checks.
	 */
	ctl->pid = NULL;
```

```130:133:kx/移植/snd/sound/core/control.c
	snd_ctl_empty_read_queue(ctl);
	if (ctl->pid)
		put_pid(ctl->pid);
	kfree(ctl);
```

**pcm：**

```text
aplay 退出
  → snd_pcm_release 路径
    → snd_pcm_detach_substream()
      → put_pid(substream->pid)       ← 同源
```

```980:984:kx/移植/snd/sound/core/pcm.c
	/*
	 * OOT: same task_pid / put_pid ABI trap as DRM file->pid and
	 * snd_ctl (amixer oops on close). Skip; only for proc/debug.
	 */
	substream->pid = NULL;
```

```1014:1016:kx/移植/snd/sound/core/pcm.c
	if (substream->pid)
		put_pid(substream->pid);
	substream->pid = NULL;
```

**口述一句：**  
和 DRM 同一类 ABI：都是「open 存 pid、release `put_pid`」，所以显示、音频一起改，不是两个无关 bug。

---

### 链 C：rockchipdrm component bind 失败 → unbind 二次 Oops

**框架路径（DRM component）：**

```text
insmod rockchipdrm
  → platform probe → component master bind
    → component_bind_all()
      → vop2_bind()                         [rockchip_drm_vop2.c]
        → … crtc/plane …
        → vop2_wb_connector_init()          // 可能失败（-28 ENOSPC 等）
      → rockchip_lvds_bind()                // 也可能 -28
    （任一步失败）
  → 错误路径 component_unbind_all()
    → vop2_unbind()
      → 清 plane/crtc
      → vop2_wb_connector_destory()
        → drm_encoder_cleanup(&wb.encoder)  ← 未 init 则 NULL 炸
```

**日志对应关系：**  
`pc : drm_encoder_cleanup` + `lr : vop2_unbind` = 上面这条错误路径，不是 modeset 主路径。

**加固（仓库）：**

```3395:3406:kx/移植/drm/drm/rockchip/rockchip_drm_vop2.c
static void vop2_wb_connector_destory(struct vop2 *vop2)
{
	/*
	 * drm_writeback_connector_init() may fail after partial setup and
	 * already clean up the encoder; do not touch a never-inited encoder.
	 */
	if (!vop2->wb.conn.encoder.dev)
		return;

	drm_encoder_cleanup(&vop2->wb.conn.encoder);
	drm_connector_cleanup(&vop2->wb.conn.base);
}
```

```12964:12983:kx/移植/drm/drm/rockchip/rockchip_drm_vop2.c
static void vop2_unbind(struct device *dev, struct device *master, void *data)
{
	...
	vop2_wb_connector_destory(vop2);
}
```

**口述一句：**  
诱因是 bind/`ida`/`gfp` ABI 或 DT plane-mask；致命一击是 **失败路径对半初始化 encoder 做 cleanup**。面试要主动分「诱因层」和「二次伤害层」。

---

### 链 D：KMS 已起来却进 `fbcon_startup` — 我们砍掉的那一截

**原 SDK 意图路径：**

```text
rockchip_drm_bind() 成功 component_bind_all 之后
  → rockchip_drm_fbdev_init()     // 接 fbdev/fbcon
    → … 注册 fb_info …
      → take_over_console / fbcon_startup   ← OOT 与现核 fb ABI 不一致则 Oops
  → drm_dev_register()
```

**OOT 实际路径（仓库已 skip）：**

```1957:1966:kx/移植/drm/drm/rockchip/rockchip_drm_drv.c
	/*
	 * Skip DRM fbdev/fbcon on this OOT stack: built-in fbcon and OOT
	 * drm_kms_helper disagree on fb_info layout and panic in
	 * fbcon_startup(). Qt uses /dev/dri (KMS), not /dev/fbN.
	 */
	DRM_DEV_INFO(dev, "skip rockchip_drm_fbdev_init (OOT/fbcon ABI)\n");

	drm_dev->mode_config.allow_fb_modifiers = true;

	ret = drm_dev_register(drm_dev, 0);
```

**用户态出图链（不经 fbcon）：**

```text
Qt: linuxfb + QT_QPA_FB_DRM=1
  → open /dev/dri/card0
  → DRM_IOCTL_MODE_CREATE_DUMB / mmap / Atomic 或 legacy modeset
  → VOP2 scanout LVDS
```

---

### 链 E：音频组卡 — bridge 补上的缺失一环

**正常 ASoC 期望：**

```text
rk808 MFD probe
  → 按 mfd_cell 创建 platform "rk817-codec"
    → snd-soc-rk817 probe（parent drvdata = struct rk808 / regmap）
      → DAI 与 machine（multicodecs）组 card
        → /proc/asound/cards、/dev/snd/*
```

**现网缺口：** Image `SOUND=n` 时 `rk808.ko` 往往 **没有 codec mfd_cell** → DT 有节点也不创建 platform 设备。

**bridge 插入点（自研）：**

```text
insmod rk809_codec_bridge
  → of_find_compatible_node("rockchip,rk817-codec")
  → of_get_parent → of_find_i2c_device_by_node (RK809 @0-0020)
  → 检查 dev_get_drvdata(&client->dev)   // 要有 rk808 私有数据
  → platform_device_alloc("rk817-codec")
  → pdev->dev.parent = &client->dev; pdev->dev.of_node = codec_np
  → platform_device_add()
    → 触发 snd-soc-rk817.probe
```

代码：`kx/移植/snd/rk809-codec-bridge/rk809_codec_bridge.c`（`rk809_codec_bridge_init`）。

**出声链（组卡之后）：**

```text
aplay → PCM write
  → ASoC CPU DAI (SAI0/I2S) ↔ Codec DAI (RK809)
  → HPL/HPR + GPIO3_C6 PA
  mixer: Playback Path = SPK_HP
```

---

### 链 F：摄像 media / vb2 / CMA

**建链与取流（框架）：**

```text
media_link_setup（sensor→dphy→mipi→rkcif→rkisp）
  → VIDIOC_REQBUFS / QBUF / STREAMON
    → vb2 → videobuf2-cma-sg
      → cma_alloc(count≈1853)              // 现核未导出 → media_deps 提供
        → 我们：dma_alloc_from_contiguous() // 真 CMA，见 cma_shim.c
  → DQBUF → NV12
并行：rkaiq_3A_server 订 params/stats 事件，跑 AE/AWB
```

**shim 关键实现：**

```106:114:kx/移植/cam/media-deps/cma_shim.c
static struct page *try_dma_cma(size_t count, unsigned int align)
{
	...
	/* NULL dev → vmlinux default 32MiB CMA, not our dummy pointer */
	return dma_alloc_from_contiguous(NULL, count, al, true);
}
```

假 CMA（`alloc_pages`+`split_page`）会撞 `#236` `MAX_ORDER=11`（单次约 4MB），而一帧约 8MB → 二次 `REQBUFS` 失败。面试要能画出：**vb2 → cma_alloc 符号 → 真 CMA API**，不是应用层随便 malloc。

---

### 链 G：STREAMOFF / 3A 握手（二次抓拍 UAF）

**停流框架路径（OOT 已改顺序）：**

```text
用户态 STREAMOFF / 停 ISP
  → rkisp 内部 stop 路径（isp on=false）
    → rkisp_isp_stop()
    → rkisp_stop_3a_run()              // ① 先发 STREAM_STOP 事件，等 3A
         v4l2_event_queue(CIFISP_V4L2_EVENT_STREAM_STOP)
         wait_event_timeout(!params_vdev->streamon)
    → rkisp_params_stream_stop()       // ② 再停 params；params 仍 open 则 keep IQ CMA
```

```3132:3140:kx/移植/cam/video_rkisp/rkisp.c
		/*
		 * OOT: STREAM_STOP first so rkaiq sysctl_stop() can
		 * STREAMOFF stats/params. params_stream_stop still skips
		 * CMA free while 3A holds the params fd (dma_fd mmap
		 * lives across grabs). SDK builtin media pins those
		 * pages; this OOT vb2/CMA path does not.
		 */
		rkisp_stop_3a_run(isp_dev);
		rkisp_params_stream_stop(&isp_dev->params_vdev);
```

```2195:2210:kx/移植/cam/video_rkisp/rkisp.c
static void rkisp_stop_3a_run(struct rkisp_device *dev)
{
	...
	struct v4l2_event ev = {
		.type = CIFISP_V4L2_EVENT_STREAM_STOP,
	};
	...
	v4l2_event_queue(vdev, &ev);
	ret = wait_event_timeout(dev->sync_onoff, !params_vdev->streamon,
				 msecs_to_jiffies(ret));
```

**错误顺序会怎样：**  
先 `params_stream_stop` 拆 IQ/CMA，3A 仍 mmap `dma_fd` → UAF → 二次 `grab_3a` Oops。  
SDK 内置 media 常把页钉住，OOT 路径钉不住，所以必须改握手顺序。

**开流对称记忆：** `rkisp_start_3a_run` → 配 CIF → `rkisp_isp_start`（同文件 on=true 分支）。

---

### 链 H：模块加载（通用，配 vermagic / Unknown symbol）

```text
insmod xxx.ko
  → load_module
    → 校验 vermagic（失败：Invalid module format）
    → 解析未解析符号（失败：Unknown symbol xxx）
    → 调用 module_init / platform_driver_probe / component bind
```

显示装载顺序固化在 `drm-kos-198/insmod.sh`（deps → helpers → drm → rockchipdrm…）；  
摄像 **`media_deps` 必须最先**（先补 `cma_alloc` 等符号）。

---

### 面试怎么用这些链

| 简历原话 | 指着哪条链答 |
|----------|----------------|
| `put_pid` Oops | 链 A / B |
| bind `-28` / encoder cleanup | 链 C |
| skip fbdev / KMS 出图 | 链 D |
| codec bridge / 组卡 | 链 E |
| CMA / 二次 REQBUFS | 链 F |
| 二次抓拍 / 3A UAF | 链 G |
| vermagic / 缺符号 | 链 H |

被问「完整调用链」时：**先画用户态 → VFS/ioctl → 框架函数 → 你改的那一帧**，再落到根因；不要只背“ABI 不一致”四个字。

---

## 1. 约束与方法论

### Q1. 为什么不能换核？你怎么在现核上补显示/音频/相机？

**答：**  
量产 Image 验签，整包换核过不了签名校验，也不能随便开 `CONFIG_DRM=y` 重编刷进去。现网把 DRM / SOUND / MEDIA 裁掉了，所以没有 `/dev/dri`、`/proc/asound`、完整 V4L2。我做的是：**DTB 单独升级**恢复 SoC/板级节点；**OOT `.ko`** 把子系统以模块形式挂上去；缺符号用 deps/shim 补；补丁只改移植目录里的驱动副本，不改 SDK 原树、不改验签 Image。

### Q2. vermagic 对齐了，为什么还会 Oops？vermagic 和 ABI 有什么区别？

**答：**  
- **vermagic**：字符串检查（如 `5.10.198 SMP preempt ...`）。不对 → `Invalid module format` / `bad vermagic`，往往装都装不上。  
- **ABI**：结构体布局、导出符号、内联行为是否和正在跑的核一致。vermagic 对了只说明“版本字符串对”，**不保证** `task_struct`、`device`、`gfp` 标志等和现核一样。  
我们踩过：强制 `-f` 装上后，probe 里 `of_*` 直接野指针 Oops——根因是按 **226 头**理解布局，跑在 **198 #236** 上。正确做法是 `switch-kernel-abi.sh 198`，用 198 ABI 头重编，而不是只改 `SUBLEVEL` 字符串。

### Q3. 拿到串口日志，你怎么判断问题类型？

**答：**  
1. 串口常开，`insmod` 尽量一个一个来。  
2. 搜：`Unknown symbol` / `Invalid module format` / `Oops` / `Unable to handle` / `Call trace` / `pc` / `lr`。  
3. 看 `Comm:`（`insmod` / `modetest` / `amixer` / `v4l2_grab` / `rkaiq_3A_server`）和 `Modules linked in:` 里带 `(O+)` 的模块。  
4. 分类：  
   - 装失败、系统还活着 → 多半缺符号或 vermagic；  
   - `Internal error: Oops` → 先当内核崩溃读栈，再谈修；  
   - 有设备但无声/无图 → 先 DT / MFD / CMA / 3A 流程，不一定是 Oops。  
日志几乎从不写 “ABI mismatch”，ABI 是事后根据栈和编译环境推出来的。

### Q4. Oops 和 panic 在你板上是什么关系？

**答：**  
串口里先出现的通常是 **`Internal error: Oops`**。现网若开了 `panic_on_oops` 或有看门狗，体感就是“挂完重启”，不一定总能刷完整的 `Kernel panic - not syncing`。排查时先按 Oops 锁定 `pc`/`lr`/`(O+)`，不要一上来只说“死机了”。

---

## 2. `put_pid` Oops（显示 + 音频，高频深挖）

### Q5. 说一下 `put_pid` 那次，Call Trace 怎么读？

**答（显示）：**  
现象：`modetest -c` 已能列 connector，**退出关 `/dev/dri/card0` 时**崩。  
关键栈：

```text
pc : put_pid.part.0+...
lr : put_pid+...
Call trace:
  put_pid.part.0
  put_pid
  drm_release   [drm]
Comm: modetest
```

说明不是 `insmod` 瞬间炸，而是 **release 路径**对 `file->pid` 做 `put_pid`。`file->pid` 在 open 时由模块侧 `task_pid(current)` 填入；OOT `drm.ko` 按编译头里的 `task_struct` 取 pid，和现网 `#236` 布局不一致 → 存的是垃圾指针 → close 时 `put_pid` Oops。

**音频同源：** `Comm: amixer`/`aplay`，栈在 `snd_ctl_release` 或 pcm detach → `put_pid`，对应 `ctl->pid` / `substream->pid`。

### Q6. 你怎么修的？有副作用吗？

**答：**  
OOT 场景下不依赖 DRM/ALSA 的 pid 跟踪做权限/调试统计，采用最小改动：  
- `drm_file.c`：`file->pid = NULL`（跳过错误的 `task_pid`）  
- `sound/core/control.c`：`ctl->pid = NULL`  
- `sound/core/pcm.c`：attach 时 `substream->pid = NULL`  

副作用：丢了“哪个进程占着 fd”这类内核侧 pid 信息；对我们外挂验证和产品路径可接受。更干净的长期方案是 **整核与头文件同源重编并过签**，但现网验签不允许。验证：`modetest` / `amixer` / `aplay` 正常退出不再 Oops。

### Q7. 为什么说 DRM 和 ALSA 是同源问题？

**答：**  
两套子系统都在 open 时保存 `task_pid(current)`，release 时 `put_pid`。根因都是 **模块对 `#236` `task_struct` 布局理解错误**，不是显示逻辑和音频逻辑各修各的偶然 bug。所以修法对称，也说明问题在 ABI，不在业务功能本身。

---

## 3. OF 野指针 / ABI 头

### Q8. `panel_simple` / `rockchipdrm` 一挂就 Oops，`pc` 在 `of_*`，怎么解释？

**答：**  
例如：

```text
Unable to handle kernel paging request at virtual address 00000000ffffffff
pc : __of_device_is_compatible+...
lr : of_match_node+...
Modules linked in: panel_simple(O+) ...
Comm: insmod
```

或 `pc` 在 `of_device_is_available`，前面还有 `deferred probe timeout`。  
含义：正在 DT compatible / available 检查时解引用了坏指针——传入的 `device`/节点指针不可信。根因方向是 **OOT 按 226 头理解的 `struct device` / platform / OF 相关布局与 198 #236 不一致**，probe 一开始就踩错偏移。  
处理：用板上 config + **198 ABI 头**重编；保证依赖 ko 顺序和 DT `status=okay`；不要只改 vermagic 字符串继续用 226 布局。

### Q9. `switch-kernel-abi.sh 198` 具体干什么？

**答：**  
维护两套 ABI 头库（`abi-headers/198` 与 `226`），编 OOT 前切到 **198**，让模块里的结构体、标志位与现网一致；做完 SDK 整编相关工作再切回 226。关键点是 **布局对齐**，不是只把版本号写成 198。

---

## 4. 显示：错误路径与 fbcon

### Q10. LVDS bind 失败后为什么还会 Oops？`-28` 是什么？

**答：**  
分层看：  
1. **诱因**：日志有 `plane mask: 0x0`、writeback init failed、`rockchip_lvds_bind` 失败 **`-28`（`ENOSPC`）**。当时还叠加 226 的 `gfp.h`/XA 标志与 198 不一致，IDA/IDR 分配异常。  
2. **二次伤害**：bind 失败走 unbind，`lr` 在 `vop2_unbind`，`pc` 在 `drm_encoder_cleanup`，对 **尚未 init 完的 encoder** cleanup → NULL 指针 Oops。  
3. **修复**：ABI 换回 198 的 `gfp` 等头；DT 补齐 plane-mask；代码加固——encoder 未 init 则不要调 `drm_encoder_cleanup`。  
验证：能看到 lvds bound，且失败时不再进这条 Oops。

### Q11. 为什么要 skip `rockchip_drm_fbdev_init`？不做 fbdev 怎么给 Qt 出图？

**答：**  
KMS 主路径已经 bound，却在 `fbcon_startup` 空指针 Oops——OOT DRM 去接现核 **fbcon/fbdev** 时 ABI/状态不对，现核本来也不是按 DRM+fbcon 这套编的。  
处理：跳过 `rockchip_drm_fbdev_init`（日志有 `skip rockchip_drm_fbdev_init (OOT/fbcon ABI)`），不依赖 `/dev/fb0` fbcon。  
Qt：`QT_QPA_PLATFORM=linuxfb` + `QT_QPA_FB_DRM=1`，走 **DRM dumb/KMS** 出图。  
补充：`iommu=0` 可能影响是否黑屏，但那次直接死因是 fbcon，要分开讲。

---

## 5. 摄像：canary / CMA / 3A（重点准备）

### Q12. `stack_canary` 1208 vs 1192 是怎么回事？

**答：**  
Stack protector 会从 `current->stack_canary` 取金丝雀。偏移来自 `asm-offsets.h` 的 `TSK_STACK_CANARY`。  
- 本地按 SDK tree `.config` 常算出 **1208**  
- 现网 `#236` headers 是 **1192**  

模块用错偏移，一旦路径里 `schedule()`（例如 `v4l2_event_dequeue` / DQEVENT 睡眠），读错 canary → **假 stack-protector panic**，看起来像栈被破坏，其实是 ABI。  
修复：`build_cam_kos.sh` 编前把 `TSK_STACK_CANARY` 打成现网 **1192**，并用 `objdump` 检查 `videodev`/`video_rkcif`/`video_rkisp` 等不应再出现 `#1208`。

### Q13. 现核有 CMA，为什么还要写 `cma_shim`？假 CMA 错在哪？

**答：**  
Image 有默认约 **32MB DMA-CMA**，但 **`cma_alloc`/`cma_release` 未导出给模块**；OOT `videobuf2-cma-sg` 又硬依赖它们 → `Unknown symbol cma_alloc`。  
曾用假实现：`alloc_pages` + `split_page`。`#236` `MAX_ORDER=11`，buddy 单次最大约 **4MB**；一帧 2592×1944 NV12 要约 **8MB**。第一次可能拼出来，第二次碎片化后 `REQBUFS` 失败（日志类似 `cma_alloc: fail count=1853 order=11`）。  
正确：shim 导出的 `cma_alloc` 内部走已导出的 **`dma_alloc_from_contiguous()`**（真 CMA），不够再 `alloc_contig_range`；`media_deps.ko` 必须最先装；抓拍默认少 buffer（如 `-b 2`）。成功标志：`media_deps cma_alloc: dma-cma count=1853` 一类日志。

### Q14. 无 IOMMU 时你改了 ISP 的什么？为什么？

**答：**  
DT 可能列了 iommus，但实际拿不到可用 domain → 强制 `is_mmu=0`、`contig=1`，走连续内存。  
无 IOMMU 时若仍让 BAY3D/LDCH/CAC/3DLUT 等走 DDR IQ，会砸内存；stats 侧也不使能依赖 MMU 的 `3A_DDR_WRITE`。  
代价：没有硬件 3DNR/mesh 等；**AE/AWB/CCM 仍可跑，彩图可用**。这是在验签核约束下的取舍，不是功能没做完就停。

### Q15. 二次抓拍 Oops / UAF，STREAMOFF 顺序为什么要改？

**答：**  
OOT vb2/CMA 不会像内置 media 那样长期钉住 IQ 页。SDK 默认若先 `params_stream_stop` 再通知 3A，OOT 上容易出现：**3A 仍持有 dma_fd mmap，内核已拆缓冲 → UAF/Oops**。  
改法（`video_rkisp` 副本）：  
1. STREAMOFF **先 `rkisp_stop_3a_run`，再 `rkisp_params_stream_stop`**；  
2. params 仍 open 时 **keep IQ CMA**；  
3. 无 IOMMU 时 skip 危险 IQ DDR 模块；  
4. ISR/vb2 加合法性检查防 poison。  

验证：`insmod.sh` → `start_3a.sh` → 连续两次 `grab_3a.sh` 都能写出 NV12；看 Y/UV mean，`uv0%` 不要接近 100（否则是 3A/IQ 流程问题，不一定是内核 Oops）。

### Q16. 灰图和内核 Oops 怎么区分？

**答：**  
- 内核 Oops：串口有 `Unable to handle` / `Internal error: Oops` / Call Trace。  
- 灰图 / `uv0%≈100`：文件有了但 UV 异常 → 多半 3A 没跑、被杀、或误跑旧抓拍脚本重搭 link；按用户态流程查，不要先当内存破坏。  
rkaiq 的 `Bad media topology media2–15`、CIF `video1` open fail 在我们环境可忽略。

---

## 6. 音频：bridge 与出声

### Q17. DT 有 codec 节点，为什么还组不出声卡？bridge 做什么？

**答：**  
DT 有 `rockchip,rk817-codec` 只表示硬件描述在；现网 `rk808.ko` 在 `# CONFIG_SOUND is not set` 时编，**往往去掉了 codec 的 MFD cell**，不会按 OF 创建 platform 子设备。`snd-soc-rk817` 也就 bind 不上。  
不能改验签 Image 里的 `rk808.ko`，所以写 **`rk809_codec_bridge.ko`**：找到 OF 节点，挂到 RK809 I2C client（如 `0-0020`）下，创建 `platform_device("rk817-codec")`，让 codec 驱动 probe，并拿到 parent 的 regmap/drvdata。  
成功：`rk809_codec_bridge: created rk817-codec`，`/proc/asound/cards` 有卡。

### Q18. 有声卡、`aplay` 返回成功但没声，怎么查？

**答：**  
先排除内核 Oops 和用户态 alsa 配置（缺 `alsa.conf` 时要用私有 `run.sh` + `ALSA_CONFIG_PATH`，且不要乱 `LD_LIBRARY_PATH` 污染系统 glibc）。  
本板是 RK809 HPL/HPR + **GPIO3_C6** 外置功放，mixer 需 **`Playback Path=SPK_HP`**，单独 `SPK` 常无效。示波器核对 I2S 时钟/数据后再看功放使能。

---

## 7. 模块依赖、符号、工程化

### Q19. `Unknown symbol` 怎么处理？举两个例子。

**答：**  
装失败但系统还活着 → 链接依赖没满足。`grep /proc/kallsyms`，没有就说明现核当初没编进或没导出。  
例子：  
- DRM：`hdmi_*` / `of_get_videomode` / `dma_fence_signal_timestamp` → `drm_deps.ko` 等 OOT 导出；`fb_deferred_io_*` → `fb_defio`；顺序固化在 `insmod.sh`。  
- Media：`cma_alloc` / `frame_vector_*` → `media_deps.ko` 最先装。  

这和 Oops 要分开讲：缺符号是“装不上”，Oops 是“装上了或运行中炸了”。

### Q20. 补丁为什么不改 SDK 原树？

**答：**  
验签约束下交付物是 **OOT 包 + DTB**；改 SDK `kernel-5.10/drivers/...` 容易和正式整编、他人合入冲突，也不等于能进现网 Image。我们把 drm/sound/isp 等拷到移植目录做最小 diff，用构建脚本强制 ABI=198、canary=1192，保证可重复产出 `*-kos-198`。

---

## 8. 验证、边界与“挖坑题”

### Q21. 修完怎么证明好了？

**答（按子系统）：**  
- 显示：`insmod` 见 skip fbdev + Initialized rockchip；`/dev/dri/card0`；`modetest` 列 connector 且**正常退出**；Qt KMS 出图；重复开关不 Oops。  
- 音频：有 `/proc/asound/cards`；`play.sh` 可闻；`amixer`/`aplay` **退出无 put_pid Oops**。  
- 摄像：`is_mmu=0 contig=1`；真 CMA 分配日志；两次 `grab_3a` 都有文件；彩图 UV 正常。

### Q22. `pid=NULL` / skip fbdev 是不是取巧？量产怎么看？

**答：**  
在 **不能换核、必须 OOT** 的前提下，这是对 ABI 缺口的最小闭环，不是隐瞒崩溃。副作用清楚：不做 pid 跟踪、不走 fbcon。若公司允许重签换核，应让内核与模块同源编译，从根上消掉布局差。面试里主动说清取舍，比假装“完美补丁”更稳。

### Q23. 你这段工作和“从零写驱动”的难点差在哪？

**答：**  
从零写驱动难点是协议与框架；我这段难点是 **在不可改的验签核上，把裁掉的子系统以外挂形式接回去**，并处理 vermagic、未导出符号、结构体 ABI、错误路径二次 Oops、以及相机侧连续内存与 3A 生命周期。考核的是读栈、对齐 ABI、做可验证的最小修复。

### Q24. 简历里“用户态崩溃”和“内核 Oops”分别指什么？（防口径打架）

**答：**  
严格说，关 DRM/ALSA fd 时挂掉是 **内核 Oops**（`put_pid`），体感像应用一退机子就挂；fbcon、OF、encoder cleanup 也是内核 Oops。灰图、`Invalid CTL hw:0`、组不出卡等是用户态或配置问题。面试统一用 Oops/Call Trace 口径，避免说成单纯 Qt 崩了。

---

## 9. 反问面试官（可选，显得清楚边界）

- 贵司量产内核是否验签？外挂模块是否允许？ABI 如何冻结？  
- 显示是否必须 fbdev/fbcon，还是 KMS 即可？  
- 相机是否强制 IOMMU / 硬件 3DNR？无 IOMMU 方案能否接受？  

---

## 10. 考前速记卡（面试前 10 分钟看）

1. **总约束**：198 #236 验签不换核；DRM/SOUND/MEDIA 裁掉 → DTB + OOT。  
2. **方法论**：`pc`/`lr`/`Comm`/`(O+)`；vermagic ≠ ABI。  
3. **put_pid**：`drm_release`/`snd_*_release` → 垃圾 pid → `pid=NULL`。  
4. **OF Oops**：226 头挂 198 → 切 198 ABI 重编。  
5. **显示**：`-28` + 空 encoder cleanup 加固；skip fbdev；Qt KMS dumb。  
6. **canary**：1208→1192，假栈破坏。  
7. **CMA**：未导出 → shim 走 `dma_alloc_from_contiguous`；假 buddy 二次失败（4MB vs 8MB）。  
8. **3A**：先 stop_3a 再 params_stop；keep IQ；无 IOMMU skip DDR IQ。  
9. **音频**：MFD 无 cell → `rk809_codec_bridge`；Path=`SPK_HP`。  
10. **验证**：关 fd 不 Oops；二次 grab 有彩图；能说局限与更干净方案。

---

## 附录：一句话根因表（被追问时用）

| 现象 | 一句话根因 | 一句话修复 |
|------|------------|------------|
| bad vermagic | 模块 226 vs 核 198 | ABI198 重编 |
| Unknown symbol | 现核未编进/未导出 | deps/shim + 顺序 |
| of_* 野指针 Oops | 结构体布局错 | 198 头重编 |
| drm_encoder_cleanup Oops | bind 失败路径未 init | 加固 unbind + ABI/DT |
| fbcon_startup Oops | OOT 接 fbcon ABI 不对 | skip fbdev_init，走 KMS |
| put_pid Oops | task_struct 取错 pid | pid=NULL |
| 假 stack-protector | canary 偏移 1208/1192 | 强制 1192 |
| 二次 REQBUFS 失败 | 假 CMA + MAX_ORDER | 真 DMA-CMA shim |
| 二次抓拍 Oops | 3A 仍映射已释放缓冲 | 先停 3A；keep IQ |
| 无声卡 | MFD 无 codec cell | codec bridge |
| 播完无声 | 功放 Path 不对 | SPK_HP + 查 PA GPIO |
