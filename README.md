<div align="center">

![FP Gravity Banner](PublishRes/KV_1.jpg)

# FP Gravity

**TapTap 聚光灯 48 小时 GameJam 作品 · 2D 重力旋转平台跳跃解谜游戏**

[![TapTap](https://img.shields.io/badge/TapTap-FP%20Gravity-00D9C5?style=flat-square)](https://www.taptap.cn/app/763754?os=pc)
[![Unity](https://img.shields.io/badge/Unity-2022.3.53f1c1-222C37?style=flat-square&logo=unity)](https://unity.com/)
[![URP 2D](https://img.shields.io/badge/URP%202D-14.0.11-4C566A?style=flat-square)](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@14.0/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

[TapTap 游戏主页](https://www.taptap.cn/app/763754?os=pc) · [姐妹作《沙洛克 (FP Sanlock)》](https://github.com/fpgames/fp-sanlock)

</div>

---

## 游戏简介

**《FP Gravity》** 是一支三人小队在 **TapTap 聚光灯 48 小时 GameJam** 中完成的 2D 平台跳跃解谜游戏（TapTap 评分 **8.9**）。

游戏以《派对之星 / Flash Party》中的角色 **白雪（SnowWhite）** 为主角，将动作挥击与**空间重力旋转**结合起来：在关卡中触碰旋转机关让整个世界 90° 翻转，借助风场、移动平台、挥剑与发球击打开关与障碍，最终找到并击中通往下一关的苹果，解开一连串反直觉的重力谜题。

> 本仓库已从原始双 GameJam 合集仓库拆分为独立开源工程，同时保留了完整的提交历史（历史中硬编码的 TapSDK 凭证已完成脱敏）。下一届聚光灯 GameJam 的续作项目 **《沙洛克 (FP Sanlock)》** 见 [fpgames/fp-sanlock](https://github.com/fpgames/fp-sanlock)。

---

## 实机演示视频

<div align="center">

[![FP Gravity 实机演示预览（点击观看完整 1080p60 有声视频）](PublishRes/GameplayPreview.webp)](https://www.taptap.cn/video/5061622)

**完整 1080p60 有声视频（32s）**：[TapTap 在线观看](https://www.taptap.cn/video/5061622) · [GitHub Release 下载 MP4 原片](https://github.com/fpgames/fp-gravity/releases/download/v1.0.1/fp-gravity-gameplay.mp4)

</div>

---

## 实机画面

| 关卡探索与重力翻转 | 机关解谜与平台跳跃 |
| :---: | :---: |
| ![实机画面 1](PublishRes/GameplayScreenshot_1.png) | ![实机画面 2](PublishRes/GameplayScreenshot_2.png) |

| 风场与空间路径规划 | 动作挥击与机关联动 |
| :---: | :---: |
| ![实机画面 3](PublishRes/GameplayScreenshot_3.png) | ![实机画面 4](PublishRes/GameplayScreenshot_4.png) |

---

## 核心玩法与特色

- **世界重力旋转 (`LevelRotator`)**：以触发点为轴心将整个关卡顺/逆时针平滑旋转 90°，重新定义“上下左右”与落脚点。
- **动作解谜结合 (`Player` / `Atk` / `Ball`)**：白雪支持地面与空中挥击，并可施放技能发球，用于远距离击碎木箱、触发开关或击中通关苹果（`Apple`）。
- **模块化移动平台 (`PlatformController`)**：采用策略模式封装三种运动行为——重力响应（`GravityMovementStrategy`）、循环往返（`LoopMovementStrategy`）与按钮触发（`TriggerMovementStrategy`）。
- **环境交互元素**：包含可控风场（`Wind` / `Switch`）、可破坏木箱（`Box`）、尖刺陷阱（`Spike`）与存档重生点。

---

## 操作方式

项目使用 Unity New Input System，同时支持键盘与手柄操作：

| 动作 | 键盘 | 手柄 | 说明 |
| :--- | :--- | :--- | :--- |
| 移动 | `W` `A` `S` `D` / 方向键 | 左摇杆 | 角色左右移动与方向控制 |
| 跳跃 | `Space` | 南键 (`A` / `×`) | 跳跃 |
| 攻击 / 挥击 | `J` | 西键 (`X` / `□`) | 地面/空中挥击，可破坏木箱、打球或击中苹果 |
| 技能 / 发球 | `K` | 北键 (`Y` / `△`) | 施放白雪技能发射能量球 |
| 重置 | `R` | `Start` | 快速回到当前重生点 |

---

## 快速开始

### 环境要求

- **Unity 版本**：`2022.3.53f1c1`（或兼容的 Unity 2022.3 LTS 版本）
- **主要依赖包**：URP 2D `14.0.11`、Unity Input System `1.11.2`、Cinemachine `2.10.4`、DOTween

### 克隆与运行

> **Windows 用户提示**：`CustomPackages/` 中包含路径较深的 IDE 集成文件，克隆时请开启 `core.longpaths` 避免路径过长报错。

```bash
git clone -c core.longpaths=true git@github.com:fpgames/fp-gravity.git
```

1. 打开 **Unity Hub**，点击 **Add project from disk** 选择克隆下来的 `fp-gravity` 目录。
2. 在 Unity Editor 中打开启动场景 `Assets/Scenes/GameStart.unity`（或直接打开主关卡场景 `Assets/Scenes/GameMain.unity`）。
3. 点击 **Play** 即可开始试玩。

> **关于 TapTap SDK**：开源版本已对 `Assets/Scripts/GameStart.cs` 中的 TapTap SDK 凭证做了脱敏处理，且默认跳过 TapTap PC 端启动校验（`enableTapTapVerification = false`），本地可直接按任意键进入游戏。如需接入自己的 TapTap PC 启动校验，可在 `GameStart.cs` 中填入自己的应用凭证并将 `enableTapTapVerification` 设为 `true`。

---

## 项目结构

```text
fp-gravity/
├── Assets/
│   ├── Plugins/Demigiant/DOTween/    # DOTween 补间动画插件
│   ├── Resources/
│   │   ├── Audio/                    # BGM 与音效素材
│   │   ├── Character/                # 角色特效与资源
│   │   ├── Level/                    # 关卡 Prefab（Grid、苹果、风场、移动平台、尖刺等）
│   │   ├── Sprites/                  # 白雪精灵帧动画、地牢物件与特效
│   │   ├── Tileset/                  # 关卡 Tilemap 图块集
│   │   └── UI/                       # 界面纹理与像素字体
│   ├── Scenes/
│   │   ├── GameStart.unity           # 标题与启动场景
│   │   └── GameMain.unity            # 主游戏关卡场景
│   └── Scripts/
│       ├── FrameWork/                # 事件总线与单例基类
│       ├── GamePlay/
│       │   ├── Environment/          # LevelRotator、Apple、Ball、Wind、Switch、Box、Spike 等
│       │   ├── Platform/             # 策略模式移动平台（Core / Data / Movement / Trigger）
│       │   └── Player.cs             # 主角控制、攻击、发球与物理检测
│       └── Input/                    # New Input System 动作表与输入管理
├── CustomPackages/                   # 编辑器本地扩展包
├── Packages/                         # UPM 依赖清单
├── ProjectSettings/                  # Unity 工程配置
└── PublishRes/                       # TapTap 发布用 KV、实机截图、Logo 与 Aseprite 源文件
```

---

## Shout-out & 致谢

这款 48 小时 GameJam 作品能从零打磨到顺利上架 TapTap，离不开一起熬夜爆肝、并肩作战的伙伴们！**Huge shout-out to：**

- **[@srfhuman](https://github.com/srfhuman) (srf)** — 核心搭档！两届 GameJam 全程并肩作战，从核心玩法机制、关卡打磨到体验调优一起把脑洞变成了现实。
- **[@Xzhhhh414](https://github.com/Xzhhhh414) (Xzhhhh414)** — 核心搭档！两届 GameJam 一起扛下大量开发、美术与关卡工程工作，让项目在极限时间内稳稳落地。
- **[@MagicLizi](https://github.com/MagicLizi)** — 共同开发与开源整理。

感谢在 **TapTap 聚光灯 48 小时 GameJam** 中试玩、打分和留下反馈的每一位玩家！

---

## License

本项目采用 [MIT License](LICENSE) 开源协议。

> 注：仓库中涉及的第三方插件（如 DOTween）及《派对之星 / Flash Party》相关二创角色素材遵循各自原有版权与许可条款，请勿直接用于商业发行。
