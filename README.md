# BSP 笔记库（bsp-ing）

本库两条主线：

1. **通用启动链**：U-Boot → Kernel → rootfs  
2. **SMIOS / RK3562J 实战**：验签核上的 DRM / ALSA / CAM 外挂移植 + Oops 排障

> Obsidian 关系图靠 `[[双向链接]]` 连通；文件夹只负责浏览，链接才决定图谱。

---

## 地图

```text
README（本页）
 ├─ [[启动链]]                ← U-Boot / Kernel / rootfs 总览
 │    ├─ [[uboot]]
 │    ├─ [[kernel]]
 │    └─ [[rootfs]]
 ├─ [[移植与写驱动]]          ← OOT 移植 vs 从零写驱动（面试）
 └─ [[SMIOS-RK3562J]]         ← 国网多芯项目入口
      ├─ [[移植多媒体总览]]   ← 三路 OOT 总说明（= OOT-PORTING-GUIDE）
      ├─ 显示 [[drm框架详解]] / [[drm框架移植]]
      ├─ 音频 [[ALSA框架详解]] / [[ALSA框架移植]]
      ├─ 摄像头 [[cam框架详解]] / [[cam框架移植]]
      └─ 调试 [[外挂移植和oops]] / [[OOPS和PANIC排查]]
```

---

## 快速入口

| 想看什么 | 去哪 |
|----------|------|
| 启动全流程 | [[启动链]] → [[uboot]] → [[kernel]] → [[rootfs]] |
| 项目怎么做的 | [[SMIOS-RK3562J]] → [[移植多媒体总览]] |
| 显示 / 音频 / 摄像 | [[drm框架移植]] / [[ALSA框架移植]] / [[cam框架移植]] |
| 框架原理 | [[drm框架详解]] / [[ALSA框架详解]] / [[cam框架详解]] |
| Oops / 面试深挖 | [[OOPS和PANIC排查]] / [[外挂移植和oops]] |
| 面试怎么答移植 | [[移植与写驱动]] |

---

## 目录结构

```text
bsp-ing/
├── README.md                 # 本页（库总枢纽）
├── 00-BSP基础/
│   ├── 启动链.md
│   ├── uboot.md
│   ├── kernel.md
│   ├── rootfs.md
│   └── 移植与写驱动.md
└── 01-SMIOS-RK3562J/
    ├── SMIOS-RK3562J.md      # 项目枢纽
    ├── 移植多媒体总览.md
    ├── 显示/
    ├── 音频/
    ├── 摄像头/
    └── 调试/
```
