---
aliases:
  - SMIOS-RK3562J
  - 国网多芯系统SMIOS
  - SMIOS
---

# SMIOS / RK3562J 项目笔记

> 相关：[[README]] · [[启动链]] · [[移植与写驱动]] · [[移植多媒体总览]]

**约束一句话：** 现网 Image `5.10.198 #236` **验签、不能整包换核**；SDK 源码偏 `5.10.226`。显示 / 音频 / 摄像头被裁掉，用 **可换 DTB + OOT `.ko`** 打通。

---

## 入口顺序（建议）

1. [[移植多媒体总览]] — 三路链路与上板总流程  
2. 框架原理 → 移植故事（成对读）  
3. [[外挂移植和oops]] — 面试口述  
4. [[OOPS和PANIC排查]] — 真实串口案例集  

---

## 显示（DRM）

- 原理：[[drm框架详解]]
- 移植：[[drm框架移植]]
- 排障：[[OOPS和PANIC排查]]（fbcon / put_pid / Unknown symbol）

## 音频（ALSA）

- 原理：[[ALSA框架详解]]
- 移植：[[ALSA框架移植]]
- 排障：[[OOPS和PANIC排查]]（无 `/proc/asound`、ctl pid、alsa.conf）

## 摄像头（V4L2 / ISP）

- 原理：[[cam框架详解]]
- 移植：[[cam框架移植]]
- 排障：[[OOPS和PANIC排查]]（CMA、3A/STREAMOFF、ABI）

## 调试与面试

- [[外挂移植和oops]] — 深挖题库（现象→Call Trace→根因→改法）
- [[OOPS和PANIC排查]] — 案例集（别名 `OOT-KO-OOPS-CASES`）
- [[移植与写驱动]] — OOT 移植 vs 从零写驱动怎么答

---

## 和启动链的关系

本项目**不换**验签 U-Boot/Kernel Image，重点在：

- 板级 **DTB**（节点/时钟/pinctrl）  
- **OOT 模块**补回被裁子系统  
- rootfs 侧工具与配置（Qt / alsa / rkaiq）

底层启动理论仍见：[[uboot]] · [[kernel]] · [[rootfs]]
