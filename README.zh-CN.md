<div align="center">

# Awesome Solved JEPA

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome) [![Official release pending](https://img.shields.io/badge/Release-pending-orange.svg)](#原始声明) [![Community projects](https://img.shields.io/badge/Projects-2-blue.svg)](#社区项目) [![Community resources](https://img.shields.io/badge/Resources-3-1A8F7E.svg)](#社区资源与工具) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#参与贡献)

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
- [社区项目（2）](#社区项目)
  - 🦾 [open_solved_jepa](#open_solved_jepa) · 语言指令与机器人操作
  - 🔬 [tiny-mm-jepa](#tiny-mm-jepa) · 多模态互学
- [社区资源与工具（3）](#社区资源与工具)
  - 🧭 [JEPA Radar](#jepa-radar) · 交互式指南
  - 📚 [solved-jepa](#solved-jepa) · 事件归档
  - 🔔 [jepa-watch](#jepa-watch) · 发布提醒
- [讨论时间线](#讨论时间线)
- [参与贡献](#参与贡献)

## 原始声明

> **I’ve completely solved JEPA.**<br>
> A new era—the multimodal era—is coming. I will open-source it.

**[孙俊涵（Junhan Sun）][sun-profile] · 2026 年 12 月 13 日**<br>
[原帖][sun] · [Yann LeCun 的回复][eyes] · [X 话题页][topic]

孙俊涵是浙江大学博士生。他的[导师][advisors]是浙江大学[章国锋教授][guofeng]和清华大学智能产业研究院（AIR）[赵昊助理教授][hao-zhao]。

> [!IMPORTANT]
> **截至 2026 年 12 月 15 日**，尚未找到孙俊涵为这次声明发布的论文、代码或模型权重。原帖没有说明怎样算“解决了 JEPA”。以下两个项目均为社区独立实验，目前尚无可验证的复现。

## 社区项目

以下简介、结果和图表均来自各项目的 README。点击图片可查看原图。

<a name="open_solved_jepa"></a>

### ⭐ open_solved_jepa [![GitHub stars](https://img.shields.io/github/stars/vanwayplus/open_solved_jepa.svg?style=social)](https://github.com/vanwayplus/open_solved_jepa)

[仓库][solved] · [README][solved-readme] · [技术报告][report] · [中文 FAQ][faq] · [评测][bench]

**作者 vanwayplus** · 译自[项目简介][solved-readme]

> 使用 PyTorch 和 3D MuJoCo，独立复现并压力测试 **JEPA 动作世界模型中基于切丛的语言对齐方法**，执行时无需搜索。实验覆盖全部 **40 项 LIBERO 三维操作任务**（Spatial、Object、Goal、LIBERO-10，共 360 次闭环评测），另有**三相机双臂交接红色方块与杂物干扰测试**。

- **语言对齐**　项目基于 SADL 和 INTACT-JEPA，使用冻结的 SigLIP 文本向量，让语言指令与视觉状态的变化量（Δz）对齐。
- **LIBERO**　作者报告的闭环成功率分别为 Platonic INTACT **51.7%**、静态对齐 **17.5%**、提供未来视觉子目标的对照组 **38.3%**。在长程任务 LIBERO-10 上，Platonic INTACT 的成功率为 **16.7%**。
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
