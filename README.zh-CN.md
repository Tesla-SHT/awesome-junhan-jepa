<div align="center">

# Awesome Solved JEPA

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome) [![Official release pending](https://img.shields.io/badge/Release-pending-orange.svg)](#原始声明) [![Community projects](https://img.shields.io/badge/Projects-12-blue.svg)](#社区项目) [![Community resources](https://img.shields.io/badge/Resources-6-1A8F7E.svg)](#社区资源与工具) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#参与贡献)

**孙俊涵 JEPA 声明相关的社区项目与资料。**

[English](README.md) · 简体中文

[原帖][sun] · [发布进展](#原始声明) · [项目](#社区项目) · [资源](#社区资源与工具) · [时间线](#讨论时间线)

</div>

<p align="center">
  <a href="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/04_demo2_voice_speed_control.gif"><img src="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/04_demo2_voice_speed_control.gif" width="100%" alt="轻柔、平稳、急促三种文字指令下的模拟开抽屉演示"></a><br>
  <b>社区演示 · 同一个抽屉，三种速度</b><br>
  <sub>2.04 · 3.57 · 8.95 cm/s</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/03_demo1_same_room_3_fates.gif"><img src="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/03_demo1_same_room_3_fates.gif" width="100%" alt="MuJoCo 中从同一画面出发执行三条不同指令"></a><br>
      <b>三项任务</b>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/06_demo4_bimanual_handoff_and_limit.gif"><img src="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/06_demo4_bimanual_handoff_and_limit.gif" width="100%" alt="双臂交接红色方块，测试外力干扰和相同方块造成的干扰"></a><br>
      <b>双臂交接方块</b>
    </td>
  </tr>
</table>

<p align="center"><sub>MuJoCo 演示来自 <a href="https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/README.md">vanwayplus/open_solved_jepa</a> · 点击预览查看原始 GIF</sub></p>

## 目录

- [原始声明](#原始声明)
- [社区项目（12）](#社区项目)
  - 🦾 [open_solved_jepa](#open_solved_jepa) · 语言指令与机器人操作
  - 🔬 [tiny-mm-jepa](#tiny-mm-jepa) · 多模态互学
  - 🍽️ [jepa-audit](#audit) · 餐盘反向移动测试
  - 🦾 [open-solved-jepa-repro](#repro) · MuJoCo 复现实验
  - 🧩 [split-jepa-world-models](#split-jepa) · 多模态技能识别
  - 🔬 [jepa-flow-robotwin](#jepa-flow-robotwin) · RoboTwin 双臂压力测试
  - 🔬 [solved-jepa-robotics](#solved-jepa-robotics) · 六种仿真器的视觉控制
  - 🔬 [Sun-JEPA Reappear](#sun-jepa-reappear) · 公开权重复核
  - 🔬 [jepa-independent-verification](#jepa-independent-verification) · SADL 权重与稳健性复核
  - 🔬 [jepa-p-sadl](#jepa-p-sadl) · 切空间原型
  - 🦾 [JEPA-Robot](#jepa-robot) · LIBERO 复现与融合消融
  - 🦾 [Omni-JEPA](#omni-jepa) · 桌面动作反转与控制
- [社区资源与工具（6）](#社区资源与工具)
  - 🧭 [JEPA Radar](#jepa-radar) · 交互式指南
  - 📚 [solved-jepa](#solved-jepa) · 事件归档
  - 🔔 [jepa-watch](#jepa-watch) · 发布提醒
  - 📝 [junhan_sun_jepa](#junhan-sun-jepa) · 证据梳理
  - 📚 [Has JEPA been solved?](#has-jepa-been-solved) · 可视化指南
  - 🧭 [JEPA Solved Tracker](#jepa-solved-tracker) · 发布状态面板
- [讨论时间线](#讨论时间线)
- [参与贡献](#参与贡献)

## 原始声明

> **I’ve completely solved JEPA.**<br>
> A new era—the multimodal era—is coming. I will open-source it.

**[孙俊涵（Junhan Sun）][sun-profile] · 2026 年 12 月 13 日**<br>
[原帖][sun] · [Yann LeCun 的回复][eyes] · [X 话题页][topic]

孙俊涵是浙江大学博士生。他的[导师][advisors]是浙江大学[章国锋教授][guofeng]和清华大学智能产业研究院（AIR）[赵昊助理教授][hao-zhao]。

> [!IMPORTANT]
> **截至 2026 年 12 月 18 日**，尚未找到孙俊涵为这次声明发布的论文、代码或模型权重。原帖没有说明怎样算“解决了 JEPA”。以下项目均为社区独立实验，目前尚无可验证的复现。
>
> 已查阅[孙俊涵的 GitHub][sun-github]、[ZJU3DV][lab-github]、[arXiv][sun-arxiv] 和[孙俊涵的 Hugging Face 账号][sun-weights]。[12 月的 SADL 提交][sadl-dec-update]更新的是此前发布的 SADL。

## 社区项目

以下简介、结果和图表均来自各项目的 README 或复现报告。点击图片可查看原图。

<a name="open_solved_jepa"></a>

### ⭐ open_solved_jepa [![GitHub stars](https://img.shields.io/github/stars/vanwayplus/open_solved_jepa.svg?style=social)](https://github.com/vanwayplus/open_solved_jepa)

[仓库][solved] · [README][solved-readme] · [技术报告][report] · [中文 FAQ][faq] · [评测][bench]

**作者 vanwayplus** · 译自[项目简介][solved-readme]

> 使用 PyTorch 和 3D MuJoCo，独立复现并压力测试 **JEPA 动作世界模型中基于切丛的语言对齐方法**，执行时无需搜索。实验覆盖全部 **40 项 LIBERO 三维操作任务**（Spatial、Object、Goal、LIBERO-10，共 360 次闭环评测），另有**三相机双臂交接红色方块与杂物干扰测试**。

- **语言对齐**　项目基于 SADL 和 INTACT-JEPA，使用冻结的 SigLIP 文本向量，让语言指令与视觉状态的变化量（Δz）对齐。
- **早期 LIBERO 基准**　作者报告的闭环成功率分别为 Platonic INTACT (V0) **51.7%**、静态对齐 **17.5%**、提供未来视觉子目标的对照组 **38.3%**。在长程任务 LIBERO-10 上，Platonic INTACT 的成功率为 **16.7%**。
- **[V1 对比][v1]**　每项任务使用 20 条示范，在 40 项 LIBERO 任务上各版本分别进行 120 次闭环试验。作者报告 V1 同步模式成功 **48/120** 次（**40.0%**），[双速率模式][dual]成功 **53/120** 次（**44.2%**），均低于 V0 的 **62/120** 次（**51.7%**）。
- **[中心化 Δz 更新][centered-readme]**　每项任务使用 20 段示范、每种方案进行 120 次试验，无模板 V0 在 [LIBERO-40][centered-libero] 和 LIBERO-10 上分别达到 **46.7%** 和 **23.3%**。在另一组 [800 次 MuJoCo 试验][centered-reversal]中，4 组对齐的反义指令须双向均成功才计分；双线性头得分 **75.0%**，静态对齐为 **26.6%**，仅用单向训练数据时为 **0.0%**。[动作反转原始 GIF][centered-gif]。
- **[抽屉调速演示][gif]**　作者报告，最快时的平均速度是最慢时的 **4.39 倍**。[试验记录][trials]显示，只有最快的一次在第 122 步打开了抽屉，另外两次均在第 340 步超时。

<p align="center">
  <a href="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/00_architecture_alignment.png"><img src="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/00_architecture_alignment.png" width="100%" alt="open_solved_jepa · 模型架构与切空间对齐"></a><br>
  <sub>open_solved_jepa · 模型架构与切空间对齐</sub>
</p>

<details>
<summary><strong>评测原图、代码与试验记录</strong></summary>

<p align="center">
  <a href="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/02_three_panel_benchmark.png"><img src="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/02_three_panel_benchmark.png" width="100%" alt="open_solved_jepa · LIBERO 评测、特征对齐与动作反转"></a><br>
  <sub>open_solved_jepa · LIBERO 评测、特征对齐与动作反转</sub>
</p>

[调速代码][speed] · [试验记录][trials] · [训练代码][train] · [数据划分][split] · [评测脚本][eval] · [LIBERO 结果][tasks]

</details>

<br>

<a name="tiny-mm-jepa"></a>

### ⭐ tiny-mm-jepa [![GitHub stars](https://img.shields.io/github/stars/mingyangbj/tiny-mm-jepa.svg?style=social)](https://github.com/mingyangbj/tiny-mm-jepa)

[仓库][tiny] · [README][tiny-readme] · [快速复现][tiny-start] · [JSON][results] · [致谢][notice]

**作者 mingyangbj** · 摘自[项目简介][tiny-readme]

> 一个轻量、可复现的 **JEPA + SADL 基础原理验证与学习原型**（PyTorch，原生支持 Apple Silicon MPS / CUDA / CPU）。

- **三组实验**　作者用 PyTorch 从零实现 SADL 和 SIGReg，在 **32 × 32** 的合成场景中引入视觉、文本和雷达三种模态，测试防表征坍塌、跨模态互学和小规模扩展的稳定性。
- **[跨模态互学][exp]**　两组实验都启用了 SADL。作者冻结视觉编码器后测得，纯视觉训练和三模态互学的线性探针平均准确率分别为 **59.8%** 和 **70.5%**，位置回归 R² 分别为 **0.48** 和 **0.94**。
- **模型规模**　作者报告，小、中、大三种模型的视觉探针平均准确率分别为 **69.2%**、**70.5%** 和 **72.0%**。

<p align="center">
  <a href="https://raw.githubusercontent.com/mingyangbj/tiny-mm-jepa/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/multimodal_and_scaling.svg"><img src="https://raw.githubusercontent.com/mingyangbj/tiny-mm-jepa/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/multimodal_and_scaling.svg" width="100%" alt="tiny-mm-jepa · 跨模态互学与模型规模对照"></a><br>
  <sub>tiny-mm-jepa · 跨模态互学与模型规模对照</sub>
</p>

<details>
<summary><strong>表征坍塌实验原图、代码与结果</strong></summary>

<p align="center">
  <a href="https://raw.githubusercontent.com/mingyangbj/tiny-mm-jepa/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/collapse_dynamics.svg"><img src="https://raw.githubusercontent.com/mingyangbj/tiny-mm-jepa/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/collapse_dynamics.svg" width="100%" alt="tiny-mm-jepa · 表征坍塌与 SADL"></a><br>
  <sub>tiny-mm-jepa · 表征坍塌与 SADL</sub>
</p>

[实验二][exp] · [实验配置][setup] · [指标定义][metrics] · [纯视觉数据][vision] · [三模态数据][multi]

</details>

<br>

<a name="audit"></a>

### ⭐ jepa-audit [![GitHub stars](https://img.shields.io/github/stars/leehomyc/jepa-audit.svg?style=social)](https://github.com/leehomyc/jepa-audit)

**作者 leehomyc** · [仓库][audit] · [README][audit-readme] · [测试代码][audit-source]

> 用一个简单的物体运动测试检验 JEPA 复现实验。

作者在仿真中训练了 [open_solved_jepa][solved]。在 **10 组**起点相同的配对试验中，指令从“推”改为“拉”后，夹爪回移至少 2 厘米的有 **10/10** 次，餐盘为 **0/10** 次。门槛降至 1 厘米后，餐盘有 **3/10** 次达标。

![配对试验中左侧夹爪继续推，右侧夹爪后退，餐盘留在原处][audit-image]

<br>

<a name="repro"></a>

### ⭐ open-solved-jepa-repro [![GitHub stars](https://img.shields.io/github/stars/chenlongsong0725/open-solved-jepa-repro.svg?style=social)](https://github.com/chenlongsong0725/open-solved-jepa-repro)

**作者 chenlongsong0725** · [仓库][repro] · [复现报告][repro-report] · [交互演示][repro-source]

> 集群单卡 H100（worker-0 GPU 1）从零训练 2200 步 + 纯离线缓存 + 3D MuJoCo 闭环实时渲染

作者复现了 [open_solved_jepa][solved]，报告从相同画面出发、仅改变指令的三项任务均成功（**3/3**）。在另一次包含 180 对反义词的离线测试中，动作反转率总体为 **66.1%**，“打开”和“关闭”这一组为 **0%**。

![训练曲线、各组反义词的动作反转率和不同指令下的抽屉速度][repro-image]

<br>

<a name="split-jepa"></a>

### ⭐ split-jepa-world-models [![GitHub stars](https://img.shields.io/github/stars/atveit/split-jepa-world-models.svg?style=social)](https://github.com/atveit/split-jepa-world-models)

**作者 atveit** · [仓库][split-jepa] · [README][split-jepa-readme] · [CALVIN 结果][split-jepa-source]

> 涵盖视觉、机器人、神经游戏、文本和代码的 Split-JEPA 世界模型

作者提到孙俊涵 12 月的预告及此前的 SADL 和 INTACT 工作。在 CALVIN（ABC → D，900 条轨迹）上，作者报告纯视觉训练、打乱文本和图文配对训练的准确率分别为 **35.0%**、**40.0%** 和 **54.2%**。测试仅凭视觉识别 34 类技能，未衡量任务完成率。

![CALVIN 技能识别与跨模态检索结果][split-jepa-image]

<br>

<a name="jepa-flow-robotwin"></a>

### ⭐ jepa-flow-robotwin [![GitHub stars][jepa-flow-robotwin-stars]][jepa-flow-robotwin]

**作者 sudomarcma** · [仓库][jepa-flow-robotwin] · [README][jepa-flow-robotwin-readme] · [基准结果][jepa-flow-robotwin-results] · [压力测试记录][jepa-flow-robotwin-stress]

> JEPA-Flow-50：在 RoboTwin 2.0 上独立检验“解决 JEPA”声明的双臂实验

受 [open_solved_jepa][solved] 启发，作者使用冻结的 Meta V-JEPA 2 特征训练流匹配策略。在 SAPIEN 中选取 RoboTwin 2.0 的 10 项任务，Easy 和 Hard 分别成功 **48/100** 和 **6/100** 次，训练未使用像素增广。在配对压力测试中，两次中途切换到“往回拉”的指令均未使动作反转；相同场景下的两条分支指令均使机械臂伸向红色方块。

![指令切换为往回拉后，机械臂仍继续放杯子][jepa-flow-robotwin-image]

<br>

<a name="solved-jepa-robotics"></a>

### ⭐ solved-jepa-robotics [![GitHub stars][solved-jepa-robotics-stars]][solved-jepa-robotics]

**作者 primorLee** · [仓库][solved-jepa-robotics] · [README][solved-jepa-robotics-readme] · [基准表][solved-jepa-robotics-results] · [策略代码][solved-jepa-robotics-policy]

> 一个 787 万参数的端到端 CNN 用于 6 种物理仿真器

作者注明表征训练思路来自 [open_solved_jepa][solved]。在 6 种仿真器的 92 项任务上，双帧 RGB 策略的闭环成功率为：基线 CNN **42.0%**，加入 JEPA 损失的行为克隆 **66.5%**，进一步采用 DAgger 后 **82.5%**，其中 ManiSkill3 为 **60.0%**。最高分包含 DAgger 训练，策略使用任务专属条件，未评估开放语言指令。

![六种物理仿真器中的机器人控制示例][solved-jepa-robotics-image]

<br>

<a name="sun-jepa-reappear"></a>

### ⭐ Sun-JEPA Reappear [![GitHub stars][sun-jepa-reappear-stars]][sun-jepa-reappear]

**作者 Spirtxiaoqi7** · [仓库][sun-jepa-reappear] · [README][sun-jepa-reappear-readme] · [结果 CSV][sun-jepa-reappear-results] · [实验方法][sun-jepa-reappear-methods]

> 所以我先把他之前公开的东西拿来试了一遍。

作者用已公开权重和单独的重训实验复核 12 月 13 日声明的背景。在 4 项仿真任务中，按严格成功标准、每 5 步刷新目标，正确目标组成功 **3,249/3,600** 次，错误目标组仍达到原目标 **717/3,600** 次。在训练数据更多的 TwoRoom 重训设置下，加入 SADL 后成功次数从 **296/300** 降至 **292/300**。这些结果对应更早的公开工作。

<br>

<a name="jepa-independent-verification"></a>

### ⭐ jepa-independent-verification [![GitHub stars][jepa-independent-verification-stars]][jepa-independent-verification]

**作者 hallo-me** · [仓库][jepa-independent-verification] · [README][jepa-independent-verification-readme] · [逐局结果][jepa-independent-verification-results] · [来源审查][jepa-independent-verification-audit]

> JEPA 世界模型独立复核 | SADL × INTACT Direct

来源审查将 12 月声明与更早的公开发布逐项核对。作者用 11 月公开的 SADL 权重和自编评估适配器，在 Reacher、PushT、Cube 和 TwoRoom 上报告成功 **3,412/3,600** 次，不同权重复用了相同起点。在另一组动作历史置零的 TwoRoom 配对测试中，原图成功 **60/60** 次，亮度减半和中央遮挡分别降至 **20/60** 和 **20/60**。

<br>

<a name="jepa-p-sadl"></a>

### ⭐ jepa-p-sadl [![GitHub stars][jepa-p-sadl-stars]][jepa-p-sadl]

**作者 stepupgaming** · [仓库][jepa-p-sadl] · [README][jepa-p-sadl-readme] · [布料实验结果][jepa-p-sadl-results] · [对齐代码][jepa-p-sadl-alignment]

> 独立的 Prototype JEPA-P + SADL 世界模型与毫秒级 System-2 规划实验。

该原型的切空间语言对齐模块参考了 [open_solved_jepa][solved]。在另一项含 128 个留出目标的短时域布料仿真测试中，采用联合训练的模型时，INTACT Direct 和 CEM-64 的平均顶点误差分别为 **9.78 厘米** 和 **7.06 厘米**。该实验评估的是形状目标控制。

<br>

<a name="jepa-robot"></a>

### ⭐ JEPA-Robot [![GitHub stars][jepa-robot-stars]][jepa-robot]

**作者 WPR001** · [仓库][jepa-robot] · [README][jepa-robot-readme] · [LIBERO 报告][jepa-robot-libero] · [RoboDojo 记录][jepa-robot-robodojo]

> 免搜索具身 JEPA 世界模型（开源发布）

作者复现 [open_solved_jepa][solved] 的切丛策略，并使用相同的 1,800 条训练示范测试学习式融合版本。在 LIBERO-40 上，每种模型进行 2,000 次 MuJoCo 闭环试验，切丛策略首轮成功率为 **53.30%**，融合版本为 **64.00%**。融合版本在 LIBERO-10 上为 **27.6%**，离线反义词反转率为 **0.00%**。另一个扩大规模的融合模型迁移至 RoboDojo 后，两项任务均为 **0/50**。

![切丛与融合模型在各 LIBERO 套件的闭环成功率][jepa-robot-image]

<br>

<a name="omni-jepa"></a>

### ⭐ Omni-JEPA [![GitHub stars][omni-jepa-stars]][omni-jepa]

**作者 172412593** · [仓库][omni-jepa] · [README][omni-jepa-readme] · [基准报告][omni-jepa-benchmarks]

> 支持相对锚点反转、近似平移等变性和分层执行的防坍塌切丛世界模型

作者基于 SADL 和 [open_solved_jepa][solved] 测试二维桌面连续控制。在共享默认起始位置的 96 次方块反向操作中，停止规则从绝对状态改为相对锚点后，成功次数从 **2/96** 增至 **72/96**。向前推红色方块仍仅成功 **4/24** 次。报告还记录了另一组组合任务用单个种子重训时出现的性能波动。

![桌面动作反转、空间泛化和组合控制的逐任务结果][omni-jepa-image]


## 社区资源与工具

<a name="jepa-radar"></a>

### JEPA Radar [![GitHub stars](https://img.shields.io/github/stars/wenyu-robot/jepa-radar.svg?style=social)](https://github.com/wenyu-robot/jepa-radar)

**作者 wenyu-robot** · [仓库][radar] · [README][radar-readme] · [在线体验][radar-site]

单页交互式 JEPA 研究指南，梳理 Yann LeCun 与浙大孙俊涵团队的 11 个研究里程碑。可以在 SADL 模拟器中调节编码器供给与投影端需求，也可以对比 INTACT 与 CEM 搜索。

> **前瞻推演**　作者对未来模型能力的推测尚未得到实验验证。

<p align="center">
  <a href="https://wenyu-robot.github.io/jepa-radar/"><img src="https://raw.githubusercontent.com/wenyu-robot/jepa-radar/08820ab631ebe9d26404d7fcde1498990e6b14ba/og-cover.png" width="600" alt="JEPA Radar 交互式研究指南封面，点击访问网站"></a><br>
  <sub>JEPA Radar · 封面来自 wenyu-robot</sub>
</p>

<a name="solved-jepa"></a>

### solved-jepa [![GitHub stars](https://img.shields.io/github/stars/hhxpoint/solved-jepa.svg?style=social)](https://github.com/hhxpoint/solved-jepa)

**作者 hhxpoint** · [仓库][archive] · [README][archive-readme] · [arXiv 抓取脚本][arxiv-script]

归档 12 月 13 日的声明和后续讨论，汇集事件时间线、帖文、截图，以及 INTACT、SADL 等论文的主图和核心结果。仓库附有从 arXiv 抓取最新 JEPA 论文的脚本。

<a name="jepa-watch"></a>

### jepa-watch [![GitHub stars](https://img.shields.io/github/stars/hcpdf/jepa-watch.svg?style=social)](https://github.com/hcpdf/jepa-watch)

**作者 hcpdf** · [仓库][watch] · [部署指南][watch-readme] · [工作流][watch-workflow]

通过 GitHub Actions 跟踪孙俊涵的公开发布动态。发现 GitHub 新仓库或新推送、Hugging Face 新模型或数据集，或 arXiv 上有他署名的新论文时，通过钉钉机器人发送通知。

<a name="junhan-sun-jepa"></a>

### junhan_sun_jepa [![GitHub stars](https://img.shields.io/github/stars/ThePeeps191/junhan_sun_jepa.svg?style=social)](https://github.com/ThePeeps191/junhan_sun_jepa)

**作者 ThePeeps191** · [仓库][junhan-sun-jepa] · [README][junhan-sun-jepa-readme] · [页面源码][junhan-sun-jepa-source]

> 用一页梳理孙俊涵 2026 年 12 月声称“彻底解决”JEPA 一事，涵盖原话、流出的材料、非官方代码展示的结果和尚缺的证据。

作者将转述的聊天内容标为未经核实。

<a name="has-jepa-been-solved"></a>

### Has JEPA been solved? [![GitHub stars][has-jepa-been-solved-stars]][has-jepa-been-solved]

**作者 alexisdpc** · [仓库][has-jepa-been-solved] · [README][has-jepa-been-solved-readme] · [技术笔记源码][has-jepa-been-solved-notes] · [在线指南][has-jepa-been-solved-site]

> 用可视化方式介绍孙俊涵 12 月的声明及此前的研究。

Alexis Plascencia 以玻璃杯掉落的动画讲解潜空间预测和表征坍塌，配套技术笔记推导公式并链接到原始论文。

<a name="jepa-solved-tracker"></a>

### JEPA Solved Tracker

**作者 JEPA Solved Tracker** · [网站][jepa-solved-tracker]

> 状态面板、时间线和来源，并标注最近核查时间。

独立站点，分别追踪论文、代码、权重和独立复现进展，并链接到孙俊涵原帖、此前的 SADL 和 INTACT 工作，以及 [open_solved_jepa][solved]。


## 讨论时间线

2026 年 12 月 · 北京时间 · [X 话题页][topic]

| UTC+8 | 发言人 | 讨论 |
| :--- | :--- | :--- |
| 12/13<br>22:39 | 孙俊涵 | [发帖称已解决 JEPA][sun]，提到多模态时代即将到来，并承诺开源。 |
| 12/14<br>04:36 | Yann LeCun | [在孙俊涵原帖下回复][eyes] 👀。 |
| 12/14<br>19:02 | Yann LeCun | [在同一讨论串中回复另一位用户][wait]时写道：“We'll see the results.”（等结果出来再看。） |

> **导师回应（转述）** · 据 [X 榜单 12 月 14 日的话题摘要][zhao-report]，赵昊认为结果很强。截至 12 月 15 日，尚未核实两位导师是否就这次声明公开发言。

## 参与贡献

欢迎提交与[孙俊涵原帖][sun]相关的社区实验、资料、追踪工具或官方发布进展。可以直接提交 PR，也可以在 [Issues](https://github.com/Tesla-SHT/awesome-solved-jepa/issues) 中分享来源。**实验未达预期也欢迎投稿。**

**如何提交 Pull Request**

1. **Fork 本仓库**并新建分支。先查看[已有 PR](https://github.com/Tesla-SHT/awesome-solved-jepa/pulls)，避免重复提交。
2. **同步编辑** `README.md` 和 `README.zh-CN.md`。参照[贡献指南](CONTRIBUTING.md)，注明作者，沿用或忠实翻译原项目简介，原图和演示链接请固定到具体提交。
3. **[提交 PR](https://github.com/Tesla-SHT/awesome-solved-jepa/compare)** 到 `main` 分支，附上原始来源，说明它与这次声明的关系。

<p align="center"><b><a href="#awesome-solved-jepa">返回顶部 ↑</a> · <a href="https://github.com/Tesla-SHT/awesome-solved-jepa/compare">提交 PR</a></b></p>

[sun]: https://x.com/DavidSunok47/status/2132123317746499813
[solved]: https://github.com/vanwayplus/open_solved_jepa
[tiny]: https://github.com/mingyangbj/tiny-mm-jepa
[sun-profile]: https://davidsunok.github.io/
[advisors]: https://www.sohu.com/a/1114724896_122189055
[guofeng]: https://person.zju.edu.cn/0009726
[hao-zhao]: https://air.tsinghua.edu.cn/info/1046/1945.htm
[zhao-report]: https://xbangdan.com/words/2026-12-14/#hw-3
[gif]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/assets/04_demo2_voice_speed_control.gif
[speed]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/src/eval_mujoco.py#L441-L470
[trials]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/results/demos_metrics.json#L40-L65
[train]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/src/train.py#L253-L310
[split]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/src/dataset.py#L291-L347
[eval]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/src/eval_mujoco.py#L290-L304
[tasks]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/results/mujoco_closedloop.json
[exp]: https://github.com/mingyangbj/tiny-mm-jepa/blob/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/README.md?plain=1#L64-L71
[setup]: https://github.com/mingyangbj/tiny-mm-jepa/blob/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/scripts/run_experiments.py#L127-L167
[metrics]: https://github.com/mingyangbj/tiny-mm-jepa/blob/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/src/mm_jepa/metrics.py#L161-L187
[vision]: https://github.com/mingyangbj/tiny-mm-jepa/blob/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/experiment_results.json#L2014-L2025
[multi]: https://github.com/mingyangbj/tiny-mm-jepa/blob/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/experiment_results.json#L2449-L2460
[topic]: https://x.com/i/trending/2132374702953787479
[eyes]: https://x.com/ylecun/status/2132212969824227661
[wait]: https://x.com/ylecun/status/2132431062282244154
[solved-readme]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/README.md
[report]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/docs/TECHNICAL_REPORT.md
[faq]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/docs/FAQ_CN.md
[bench]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/README.md?plain=1#L73-L101
[tiny-readme]: https://github.com/mingyangbj/tiny-mm-jepa/blob/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/README.md
[tiny-start]: https://github.com/mingyangbj/tiny-mm-jepa/blob/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/README.md?plain=1#L85-L101
[notice]: https://github.com/mingyangbj/tiny-mm-jepa/blob/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/NOTICE.md
[results]: https://github.com/mingyangbj/tiny-mm-jepa/blob/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/experiment_results.json
[radar]: https://github.com/wenyu-robot/jepa-radar
[radar-readme]: https://github.com/wenyu-robot/jepa-radar/blob/08820ab631ebe9d26404d7fcde1498990e6b14ba/README.md
[radar-site]: https://wenyu-robot.github.io/jepa-radar/
[archive]: https://github.com/hhxpoint/solved-jepa
[archive-readme]: https://github.com/hhxpoint/solved-jepa/blob/c8de6420db8b501d4ec5f97a6610a73328f83673/README.md
[arxiv-script]: https://github.com/hhxpoint/solved-jepa/blob/c8de6420db8b501d4ec5f97a6610a73328f83673/scripts/fetch_latest_jepa.py
[watch]: https://github.com/hcpdf/jepa-watch
[watch-readme]: https://github.com/hcpdf/jepa-watch/blob/8182c214237d3318ae27410de8a797e5cb721590/README.md
[watch-workflow]: https://github.com/hcpdf/jepa-watch/blob/8182c214237d3318ae27410de8a797e5cb721590/.github/workflows/jepa-watch.yml
[v1]: https://github.com/vanwayplus/open_solved_jepa/blob/3f4dbce6fc7209f7fca75a9f1de1b8c7edd332ec/README.md?plain=1#L70-L81
[dual]: https://github.com/vanwayplus/open_solved_jepa/blob/3f4dbce6fc7209f7fca75a9f1de1b8c7edd332ec/benchmarks/04_latency_optimization/v1_dualrate_libero_closedloop.json
[audit]: https://github.com/leehomyc/jepa-audit
[audit-readme]: https://github.com/leehomyc/jepa-audit/blob/98c4d2e05c4bc7fdc588e9a061d3380fb891be39/README.md
[audit-source]: https://github.com/leehomyc/jepa-audit/blob/98c4d2e05c4bc7fdc588e9a061d3380fb891be39/experiments/plate_test.py
[audit-image]: https://raw.githubusercontent.com/leehomyc/jepa-audit/98c4d2e05c4bc7fdc588e9a061d3380fb891be39/assets/plate-test.gif
[repro]: https://github.com/chenlongsong0725/open-solved-jepa-repro
[repro-report]: https://github.com/chenlongsong0725/open-solved-jepa-repro/blob/da5b47b46ecc8974b89712d941644845735ac1e8/index.html
[repro-source]: https://chenlongsong0725.github.io/open-solved-jepa-repro/
[repro-image]: https://raw.githubusercontent.com/chenlongsong0725/open-solved-jepa-repro/da5b47b46ecc8974b89712d941644845735ac1e8/assets/repro_metrics_summary.png
[split-jepa]: https://github.com/atveit/split-jepa-world-models
[split-jepa-readme]: https://github.com/atveit/split-jepa-world-models/blob/7bf4d5cbc4bcba62315b97418e522e707ec1da20/README.md
[split-jepa-source]: https://github.com/atveit/split-jepa-world-models/blob/7bf4d5cbc4bcba62315b97418e522e707ec1da20/artifacts/claim2_v2/claim2_v2_report.json
[split-jepa-image]: https://raw.githubusercontent.com/atveit/split-jepa-world-models/7bf4d5cbc4bcba62315b97418e522e707ec1da20/artifacts/claim2_v2/fig_claim2_v1_vs_v2.png
[junhan-sun-jepa]: https://github.com/ThePeeps191/junhan_sun_jepa
[junhan-sun-jepa-readme]: https://github.com/ThePeeps191/junhan_sun_jepa/blob/18f4bfb5b0d62040db2938ec226b2a2904358148/README.md
[junhan-sun-jepa-source]: https://github.com/ThePeeps191/junhan_sun_jepa/blob/18f4bfb5b0d62040db2938ec226b2a2904358148/index.html
[jepa-flow-robotwin]: https://github.com/sudomarcma/jepa-flow-robotwin
[jepa-flow-robotwin-stars]: https://img.shields.io/github/stars/sudomarcma/jepa-flow-robotwin.svg?style=social
[jepa-flow-robotwin-readme]: https://github.com/sudomarcma/jepa-flow-robotwin/blob/cf2973dfb1e3b075429ddf81bb0eb7fa8df7777d/README.md
[jepa-flow-robotwin-results]: https://github.com/sudomarcma/jepa-flow-robotwin/blob/cf2973dfb1e3b075429ddf81bb0eb7fa8df7777d/benchmarks/leaderboard.json
[jepa-flow-robotwin-stress]: https://github.com/sudomarcma/jepa-flow-robotwin/blob/cf2973dfb1e3b075429ddf81bb0eb7fa8df7777d/benchmarks/02_zero_shot_stress_tests/stress_metrics.json
[jepa-flow-robotwin-image]: https://raw.githubusercontent.com/sudomarcma/jepa-flow-robotwin/cf2973dfb1e3b075429ddf81bb0eb7fa8df7777d/assets/stress2_counterfactual_place_empty_cup.gif
[solved-jepa-robotics]: https://github.com/primorLee/solved-jepa-robotics
[solved-jepa-robotics-stars]: https://img.shields.io/github/stars/primorLee/solved-jepa-robotics.svg?style=social
[solved-jepa-robotics-readme]: https://github.com/primorLee/solved-jepa-robotics/blob/30bd27373eab9c6d3617642316d3daea8bcd7ede/README.md
[solved-jepa-robotics-results]: https://github.com/primorLee/solved-jepa-robotics/blob/30bd27373eab9c6d3617642316d3daea8bcd7ede/results/benchmarks.md
[solved-jepa-robotics-policy]: https://github.com/primorLee/solved-jepa-robotics/blob/30bd27373eab9c6d3617642316d3daea8bcd7ede/solved_jepa/unified_cnn_jepa.py
[solved-jepa-robotics-image]: https://raw.githubusercontent.com/primorLee/solved-jepa-robotics/30bd27373eab9c6d3617642316d3daea8bcd7ede/assets/teaser.jpg
[sun-jepa-reappear]: https://github.com/Spirtxiaoqi7/Sun-JEPA-Reappear
[sun-jepa-reappear-stars]: https://img.shields.io/github/stars/Spirtxiaoqi7/Sun-JEPA-Reappear.svg?style=social
[sun-jepa-reappear-readme]: https://github.com/Spirtxiaoqi7/Sun-JEPA-Reappear/blob/4a5eace056c10ece9661bb9c00be86fdd5d5b7a5/README.md
[sun-jepa-reappear-results]: https://github.com/Spirtxiaoqi7/Sun-JEPA-Reappear/blob/4a5eace056c10ece9661bb9c00be86fdd5d5b7a5/docs/summary.csv
[sun-jepa-reappear-methods]: https://github.com/Spirtxiaoqi7/Sun-JEPA-Reappear/blob/4a5eace056c10ece9661bb9c00be86fdd5d5b7a5/docs/methods.md
[jepa-independent-verification]: https://github.com/hallo-me/jepa-independent-verification
[jepa-independent-verification-stars]: https://img.shields.io/github/stars/hallo-me/jepa-independent-verification.svg?style=social
[jepa-independent-verification-readme]: https://github.com/hallo-me/jepa-independent-verification/blob/52ae96e7101238f5210aa7ddf68191a390a4723f/README.md
[jepa-independent-verification-results]: https://github.com/hallo-me/jepa-independent-verification/blob/52ae96e7101238f5210aa7ddf68191a390a4723f/results/episodes.csv
[jepa-independent-verification-audit]: https://github.com/hallo-me/jepa-independent-verification/blob/52ae96e7101238f5210aa7ddf68191a390a4723f/source_audit.md
[jepa-p-sadl]: https://github.com/stepupgaming/jepa-p-sadl
[jepa-p-sadl-stars]: https://img.shields.io/github/stars/stepupgaming/jepa-p-sadl.svg?style=social
[jepa-p-sadl-readme]: https://github.com/stepupgaming/jepa-p-sadl/blob/3c221ef8e785cd76998ddb0fe9f7fbbdf238e461/README.md
[jepa-p-sadl-results]: https://github.com/stepupgaming/jepa-p-sadl/blob/3c221ef8e785cd76998ddb0fe9f7fbbdf238e461/results_intact_cloth.json
[jepa-p-sadl-alignment]: https://github.com/stepupgaming/jepa-p-sadl/blob/3c221ef8e785cd76998ddb0fe9f7fbbdf238e461/jepa_core/platonic_intact.py
[has-jepa-been-solved]: https://github.com/alexisdpc/jepa
[has-jepa-been-solved-stars]: https://img.shields.io/github/stars/alexisdpc/jepa.svg?style=social
[has-jepa-been-solved-readme]: https://github.com/alexisdpc/jepa/blob/03b448aa04ea6dc670c68c9f77f6c0f128b8efed/README.md
[has-jepa-been-solved-notes]: https://github.com/alexisdpc/jepa/blob/03b448aa04ea6dc670c68c9f77f6c0f128b8efed/technical.html
[has-jepa-been-solved-site]: https://alexisdpc.github.io/jepa/
[jepa-solved-tracker]: https://jepasolved.com/
[sun-github]: https://github.com/DavidSunok
[lab-github]: https://github.com/zju3dv
[sun-arxiv]: https://arxiv.org/search/?query=Junhan+Sun&searchtype=author&order=-announced_date_first
[sun-weights]: https://huggingface.co/DavidSunok
[sadl-dec-update]: https://github.com/zju3dv/SADL/commit/dc19e23622091251d84ce31cf69b6f8c9e5c493c
[centered-libero]: https://github.com/vanwayplus/open_solved_jepa/blob/83d3af6bd679f65f5573591074dbd1e550533523/benchmarks/01_libero_40/v0_20shot_closedloop.json
[centered-reversal]: https://github.com/vanwayplus/open_solved_jepa/blob/83d3af6bd679f65f5573591074dbd1e550533523/benchmarks/02_unseen_language/bidirectional_zero_wlex_3d.json
[centered-readme]: https://github.com/vanwayplus/open_solved_jepa/blob/83d3af6bd679f65f5573591074dbd1e550533523/README.md
[centered-gif]: https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/83d3af6bd679f65f5573591074dbd1e550533523/assets/07_emergent_reversal_zero_wlex.gif
[jepa-robot]: https://github.com/WPR001/jepa_robotic_public
[jepa-robot-stars]: https://img.shields.io/github/stars/WPR001/jepa_robotic_public.svg?style=social
[jepa-robot-readme]: https://github.com/WPR001/jepa_robotic_public/blob/7c0277e37e157dbda5bcf1358e89f182b188ea37/README.md
[jepa-robot-libero]: https://github.com/WPR001/jepa_robotic_public/blob/7c0277e37e157dbda5bcf1358e89f182b188ea37/results/libero_32gpu_dual_branch/libero_2000ep_eval_report.md
[jepa-robot-robodojo]: https://github.com/WPR001/jepa_robotic_public/blob/7c0277e37e157dbda5bcf1358e89f182b188ea37/results/scaling_v1_vitb16_64gpu/robodojo_eval_50x2/robodojo_summary.json
[jepa-robot-image]: https://raw.githubusercontent.com/WPR001/jepa_robotic_public/7c0277e37e157dbda5bcf1358e89f182b188ea37/results/figures/libero_32gpu_2000ep_sr.png
[omni-jepa]: https://github.com/172412593/omni-jepa
[omni-jepa-stars]: https://img.shields.io/github/stars/172412593/omni-jepa.svg?style=social
[omni-jepa-readme]: https://github.com/172412593/omni-jepa/blob/49eb4fdbb6e72186d196cee503b2b643e8346fd4/README.md
[omni-jepa-benchmarks]: https://github.com/172412593/omni-jepa/blob/49eb4fdbb6e72186d196cee503b2b643e8346fd4/docs/BENCHMARKS.md
[omni-jepa-image]: https://raw.githubusercontent.com/172412593/omni-jepa/49eb4fdbb6e72186d196cee503b2b643e8346fd4/assets/fig_v3_per_task_detail.png
