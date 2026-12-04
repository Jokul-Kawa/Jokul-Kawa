<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="Jokul-Kawa — Spatial Computing, Visual SLAM &amp; AI Full-Stack Engineering" src="./assets/hero-dark.svg" width="100%" />
</picture>

</div>

<br />

## 关于我 · About

专注于 **空间计算 / 视觉 SLAM / XR 传感器数据工程** 与 **AI 驱动的全栈交互产品** 研发：

- **空间计算与视觉 SLAM**：长期实践于双目 / 单目定位建图、GTSAM 因子图优化、ORB-SLAM2/3 硬件适配、多传感器（双目 + IMU + AprilTag）融合测绘，以及 Meta Quest 3 / Carina A1088 等端侧设备的原始灰度数据集采集管线。
- **全栈交互与 AI 工程**：热衷于将确定性仿真引擎、3D Web 微缩可视化、形式化状态机验证（TLA+）与受控 AI Agent 工作流结合，打造离线可用、逻辑透明、工程规范的完整产品原型。

---

## 精选项目 · Featured Projects

### 空间计算 · 视觉 SLAM · XR 数据工程

| 项目 | 核心方向 | 亮点与工程成果 | 技术栈 |
| --- | --- | --- | --- |
| [**`apriltag_slam_ws`**](https://github.com/Jokul-Kawa/apriltag_slam_ws) | AprilTag 因子图 SLAM 与室内测绘 | 基于 GTSAM 因子图优化与 ORB-SLAM3 融合定位，支持墙壁/门洞布局自动推导（JSON/CSV/PNG/GeoJSON）及 H1~H3 手持厘米级精度测试套件 | `ROS Noetic` `C++17` `GTSAM` `ORB-SLAM3` `Python` |
| [**`nn-slam-a1088-rk3588`**](https://github.com/Jokul-Kawa/nn-slam-a1088-rk3588) | Carina A1088 实时双目 SLAM 与 VIO-Map | 将 ORB-SLAM2 适配至 OpenCV 4.2 + Pangolin 0.9.5（TUM RGB-D ATE RMSE `9.5 mm`），实现 A1088 VIO-Map 实时演示与 `A1088_RoomTrace` 房间采集定位分支 | `C++14` `ORB-SLAM2` `OpenCV 4` `Pangolin` `Open3D` |
| [**`QuestGrayDataset`**](https://github.com/Jokul-Kawa/QuestGrayDataset) | Meta Quest 3 / 3S 双目灰度数据集采集 | 调用 Horizon OS Passthrough Camera Access 与非阻塞 `AsyncGPUReadback`，同步采集 8-bit R8 灰度 PNG、6-DoF 相机位姿、内参 JSON 与 `index.csv` | `Unity` `C#` `Meta XR SDK v85` `OpenXR` |

### 交互产品 · AI 工作流 · 全栈工程

| 项目 | 核心方向 | 亮点与工程成果 | 技术栈 |
| --- | --- | --- | --- |
| [**`big-choice`**](https://github.com/Jokul-Kawa/big-choice) · [在线体验 ↗](https://rensheng-shapan.pages.dev) | 人生沙盘 · 3D 平行未来模拟器 | 纯本机 Web Worker 500 路蒙特卡洛引擎 + Three.js 3D 微缩沙盘（自动降级 SVG）+ 6 份 TLA+ 形式化模型守护 12 个核心状态机 + 可选 Cloudflare AI 中继 | `React 19` `TypeScript` `Three.js` `TLA+` `Vitest` |
| [**`football_demo`**](https://github.com/Jokul-Kawa/football_demo) | 综合足球赛事全栈 MVP | 零外部依赖 Node.js 20+ REST/SSE 后端（内置 104 场 2026 世界杯北京时间赛程）+ Flutter Material 3 移动骨架，另含 `cfl-operations-platform` 联赛运营平台分支 | `Node.js` `SSE` `Flutter` `Dart` |
| [**`football_predict`**](https://github.com/Jokul-Kawa/football_predict) | 足球情报分析 AI Agent 工作流 | 项目级隔离的 Codex 专属子代理 + PowerShell 参数化提示词构建器 + 强制区分事实/推断/反证的 12 维可追溯分析框架与产品规格库 | `Codex Subagent` `PowerShell` `Prompt Ops` |

---

## 技术栈 · Tech Stack

| 领域 | 核心技术与工具 |
| --- | --- |
| **Spatial Computing & SLAM** | ![C++](https://img.shields.io/badge/C%2B%2B14%2F17-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![ROS](https://img.shields.io/badge/ROS%20Noetic-22314E?style=flat-square&logo=ros&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV%204-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![GTSAM](https://img.shields.io/badge/GTSAM-0EA5E9?style=flat-square) ![ORB-SLAM](https://img.shields.io/badge/ORB--SLAM2%2F3-1E293B?style=flat-square) |
| **XR & 3D Graphics** | ![Unity](https://img.shields.io/badge/Unity-222222?style=flat-square&logo=unity&logoColor=white) ![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white) ![Meta XR](https://img.shields.io/badge/Meta%20XR%20SDK-0467DF?style=flat-square&logo=meta&logoColor=white) ![Three.js](https://img.shields.io/badge/Three.js%20%2F%20R3F-111111?style=flat-square&logo=threedotjs&logoColor=white) |
| **Full-Stack & Mobile** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React%2019-61DAFB?style=flat-square&logo=react&logoColor=111) ![Vite](https://img.shields.io/badge/Vite%208-646CFF?style=flat-square&logo=vite&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare%20Pages-F38020?style=flat-square&logo=cloudflarepages&logoColor=white) |
| **Verification & AI Engineering** | ![TLA+](https://img.shields.io/badge/TLA%2B%20Formal%20Spec-7C3AED?style=flat-square) ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white) ![AI Agents](https://img.shields.io/badge/Codex%20%2F%20AI%20Agents-4F46E5?style=flat-square) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |

---

## 工程原则 · Engineering Principles

- **可验证的确定性**：从 GTSAM 因子图优化与 TUM RGB-D `9.5 mm` ATE 精度回归，到用 TLA+ 形式化模型守护 12 个核心前端状态机——复杂系统应当依靠测试、基准与不变量，而不是运气。
- **从硬件管线到终端产品的闭环**：既深入处理双目矫正、异步 GPU 回读与坐标对齐，也关注真实用户的首屏体验、降级兼容性与零门槛交付。
- **边界清晰、数据透明**：坚持本地优先与隐私保护、显式区分已核验事实与推断假设、将安全与合规前置到架构设计之中。

---

<div align="center">
<sub>Built with engineering clarity · 欢迎通过仓库 Issues 交流 SLAM、XR 与 AI 全栈实践</sub>
</div>
