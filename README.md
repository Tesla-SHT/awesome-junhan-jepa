<div align="center">

# Awesome Solved JEPA

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome) [![Official release pending](https://img.shields.io/badge/Release-pending-orange.svg)](#original-announcement) [![Community projects](https://img.shields.io/badge/Projects-5-blue.svg)](#community-projects) [![Community resources](https://img.shields.io/badge/Resources-4-1A8F7E.svg)](#community-resources-and-trackers) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#contributing)

**Community projects and resources inspired by Junhan Sun’s JEPA announcement.**

English · [简体中文](README.zh-CN.md)

[Post][sun] · [Status](#original-announcement) · [Projects](#community-projects) · [Resources](#community-resources-and-trackers) · [Timeline](#discussion-on-x)

</div>

<p align="center">
  <a href="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/04_demo2_voice_speed_control.gif"><img src="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/04_demo2_voice_speed_control.gif" width="100%" alt="Three simulated drawer trials with gentle, steady and urgent text prompts"></a><br>
  <b>Community demo · Same drawer, three speeds</b><br>
  <sub>2.04 · 3.57 · 8.95 cm/s</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/03_demo1_same_room_3_fates.gif"><img src="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/03_demo1_same_room_3_fates.gif" width="100%" alt="The same starting scene leads to three different actions in MuJoCo"></a><br>
      <b>Three tasks</b>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/06_demo4_bimanual_handoff_and_limit.gif"><img src="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/06_demo4_bimanual_handoff_and_limit.gif" width="100%" alt="Two arms passing a red block, with a disturbance and with identical distractors"></a><br>
      <b>Block handoff</b>
    </td>
  </tr>
</table>

<p align="center"><sub>MuJoCo demos by <a href="https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/README.md">vanwayplus/open_solved_jepa</a> · Click any preview for the original GIF</sub></p>

## Contents

- [Original announcement](#original-announcement)
- [Community projects (5)](#community-projects)
  - 🦾 [open_solved_jepa](#open_solved_jepa) · Language-guided manipulation
  - 🔬 [tiny-mm-jepa](#tiny-mm-jepa) · Multimodal learning
  - 🍽️ [jepa-audit](#audit) · Plate reversal test
  - 🦾 [open-solved-jepa-repro](#repro) · MuJoCo replication
  - 🧩 [split-jepa-world-models](#split-jepa) · Multimodal skill recognition
- [Community resources and trackers (4)](#community-resources-and-trackers)
  - 🧭 [JEPA Radar](#jepa-radar) · Interactive guide
  - 📚 [solved-jepa](#solved-jepa) · Event archive
  - 🔔 [jepa-watch](#jepa-watch) · Release alerts
  - 📝 [junhan_sun_jepa](#junhan-sun-jepa) · Evidence summary
- [Discussion on X](#discussion-on-x)
- [Contributing](#contributing)

## Original announcement

> **I’ve completely solved JEPA.**<br>
> A new era—the multimodal era—is coming. I will open-source it.

**[Junhan Sun][sun-profile] · December 13, 2026**<br>
[Original post][sun] · [Yann LeCun’s reply][eyes] · [X topic][topic]

Sun is a PhD student at Zhejiang University. His [research advisors][advisors] are [Prof. Guofeng Zhang][guofeng] at Zhejiang University and [Asst. Prof. Hao Zhao][hao-zhao] at Tsinghua University’s Institute for AI Industry Research (AIR).

> [!IMPORTANT]
> **December 15, 2026** · We found no official paper, code or weights released for this announcement. Sun did not define “solved” in the post. The projects below are independent experiments. None is a verified reproduction of Sun’s work.

## Community projects

The descriptions and results below come from the authors’ READMEs and reports.

<a name="open_solved_jepa"></a>

### ⭐ open_solved_jepa [![GitHub stars](https://img.shields.io/github/stars/vanwayplus/open_solved_jepa.svg?style=social)](https://github.com/vanwayplus/open_solved_jepa)

[Repository][solved] · [README][solved-readme] · [Technical report][report] · [中文 FAQ][faq] · [Benchmark][bench]

**By vanwayplus** · From the [project README][solved-readme]

> An independent, zero-search PyTorch & 3D MuJoCo reproduction and stress-test audit of **Tangent-Bundle Language Grounding for JEPA Action World Models** across all **40 `LIBERO` 3D manipulation tasks** (`LIBERO-Spatial`, `LIBERO-Object`, `LIBERO-Goal`, `LIBERO-10`, 360 live closed-loop rollouts) plus a **3-camera Bimanual Red-Block Handoff & Clutter Stress Test**.

- **Language grounding.** The project builds on SADL and INTACT-JEPA. It aligns language with the change in visual state (Δz) using frozen SigLIP text embeddings.
- **LIBERO.** The project reports **51.7%** closed-loop success for Platonic INTACT (V0), **17.5%** for static alignment and **38.3%** for the visual-goal oracle with future frames. Platonic INTACT reached **16.7%** on the long-horizon LIBERO-10 suite.
- **[V1 comparison][v1].** With 20 demonstrations per task and 120 closed-loop trials per variant across 40 LIBERO tasks, the author reports **48/120** successes (**40.0%**) for synchronous V1 and **53/120** (**44.2%**) for [dual-rate V1][dual]. Both fell short of V0 at **62/120** (**51.7%**).
- **[Drawer demo][gif].** The README reports a **4.39×** speed ratio between the fastest and slowest runs. In the [trial log][trials], only the fastest run opened the drawer, at step 122. The other two timed out at 340.

<p align="center">
  <a href="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/00_architecture_alignment.png"><img src="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/00_architecture_alignment.png" width="100%" alt="open_solved_jepa · Architecture and tangent-space alignment"></a><br>
  <sub>open_solved_jepa · Architecture and tangent-space alignment</sub>
</p>

<details>
<summary><strong>Original benchmark figure, code and trial records</strong></summary>

<p align="center">
  <a href="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/02_three_panel_benchmark.png"><img src="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/02_three_panel_benchmark.png" width="100%" alt="open_solved_jepa · LIBERO results, alignment and action reversal"></a><br>
  <sub>open_solved_jepa · LIBERO results, alignment and action reversal</sub>
</p>

[Speed control][speed] · [Trial log][trials] · [Training][train] · [Data split][split] · [Evaluation][eval] · [LIBERO results][tasks]

</details>

<br>

<a name="tiny-mm-jepa"></a>

### ⭐ tiny-mm-jepa [![GitHub stars](https://img.shields.io/github/stars/mingyangbj/tiny-mm-jepa.svg?style=social)](https://github.com/mingyangbj/tiny-mm-jepa)

[Repository][tiny] · [README][tiny-readme] · [Quick start][tiny-start] · [Results JSON][results] · [Credits][notice]

**By mingyangbj** · Translated from the [Chinese README][tiny-readme]

> A lightweight, reproducible **JEPA + SADL prototype for learning and testing the fundamentals** (PyTorch, with native support for Apple Silicon MPS, CUDA and CPU).

- **Three experiments.** The author reimplemented SADL and SIGReg in PyTorch and built a **32 × 32** synthetic world with vision, text and radar. The experiments cover representation collapse, cross-modal learning and scaling.
- **[Cross-modal learning][exp].** With SADL in both runs, the author reports **59.8%** mean accuracy for vision-only training and **70.5%** for multimodal training on frozen visual features. Position R² was **0.48** and **0.94**, respectively.
- **Scaling.** The README reports mean visual probe accuracies of **69.2%**, **70.5%** and **72.0%** for the small, medium and large models.

<p align="center">
  <a href="https://raw.githubusercontent.com/mingyangbj/tiny-mm-jepa/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/multimodal_and_scaling.svg"><img src="https://raw.githubusercontent.com/mingyangbj/tiny-mm-jepa/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/multimodal_and_scaling.svg" width="100%" alt="tiny-mm-jepa · Cross-modal learning and model scaling"></a><br>
  <sub>tiny-mm-jepa · Cross-modal learning and model scaling</sub>
</p>

<details>
<summary><strong>Original collapse figure, experiment code and results</strong></summary>

<p align="center">
  <a href="https://raw.githubusercontent.com/mingyangbj/tiny-mm-jepa/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/collapse_dynamics.svg"><img src="https://raw.githubusercontent.com/mingyangbj/tiny-mm-jepa/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/collapse_dynamics.svg" width="100%" alt="tiny-mm-jepa · Representation collapse and SADL"></a><br>
  <sub>tiny-mm-jepa · Representation collapse and SADL</sub>
</p>

[Experiment 2][exp] · [Setup][setup] · [Metrics][metrics] · [Vision-only run][vision] · [Multimodal run][multi]

</details>

<br>

<a name="audit"></a>

### ⭐ jepa-audit [![GitHub stars](https://img.shields.io/github/stars/leehomyc/jepa-audit.svg?style=social)](https://github.com/leehomyc/jepa-audit)

**By leehomyc** · [Repository][audit] · [README][audit-readme] · [Plate test][audit-source]

> A JEPA replication with a simple object-level test.

The authors trained [open_solved_jepa][solved] in simulation. In **10 paired rollouts** from matching starts, switching from “push” to “pull” moved the gripper back at least 2 cm in **10/10** trials and the plate in **0/10**. At a 1 cm threshold, **3/10** plates qualified.

![Matched trials with continued pushing on the left and a retreating gripper on the right][audit-image]

<br>

<a name="repro"></a>

### ⭐ open-solved-jepa-repro [![GitHub stars](https://img.shields.io/github/stars/chenlongsong0725/open-solved-jepa-repro.svg?style=social)](https://github.com/chenlongsong0725/open-solved-jepa-repro)

**By chenlongsong0725** · [Repository][repro] · [Report (Chinese)][repro-report] · [Interactive demos (Chinese)][repro-source]

> Trained from scratch for 2,200 steps on a single H100 in a cluster, with offline caching and real-time 3D MuJoCo rendering in closed loop.

The author reran [open_solved_jepa][solved] and reports success on **3/3** tasks starting from identical images with different instructions. In a separate offline test of 180 antonym pairs, the action reversal rate was **66.1%** overall and **0%** for “open” versus “close”.

![Training curves, action reversal by antonym pair and drawer speed by prompt][repro-image]

<br>

<a name="split-jepa"></a>

### ⭐ split-jepa-world-models [![GitHub stars](https://img.shields.io/github/stars/atveit/split-jepa-world-models.svg?style=social)](https://github.com/atveit/split-jepa-world-models)

**By atveit** · [Repository][split-jepa] · [README][split-jepa-readme] · [CALVIN results][split-jepa-source]

> Split-JEPA World Models across Vision, Robotics, Neural Games, Text, and Code

The author cites Sun’s December teaser and earlier SADL and INTACT work. On CALVIN (ABC → D, 900 episodes), the author reports **35.0%** accuracy for vision-only training, **40.0%** with shuffled text and **54.2%** with paired text. The test identifies 34 skills from vision alone and does not measure task completion.

![CALVIN skill recognition and cross-modal retrieval results][split-jepa-image]

## Community resources and trackers

<a name="jepa-radar"></a>

### JEPA Radar [![GitHub stars](https://img.shields.io/github/stars/wenyu-robot/jepa-radar.svg?style=social)](https://github.com/wenyu-robot/jepa-radar)

**By wenyu-robot** · [Repository][radar] · [README][radar-readme] · [Interactive site (Chinese)][radar-site]

This interactive guide traces 11 milestones in JEPA research, covering work by Yann LeCun and Junhan Sun’s team. Adjust supply and demand in the SADL simulator or compare INTACT with CEM search.

> **Speculative analysis.** The author’s predictions about future model capabilities remain unverified.

<p align="center">
  <a href="https://wenyu-robot.github.io/jepa-radar/"><img src="https://raw.githubusercontent.com/wenyu-robot/jepa-radar/08820ab631ebe9d26404d7fcde1498990e6b14ba/og-cover.png" width="600" alt="JEPA Radar cover in Chinese, linking to the interactive research guide"></a><br>
  <sub>JEPA Radar · Original cover by wenyu-robot</sub>
</p>

<a name="solved-jepa"></a>

### solved-jepa [![GitHub stars](https://img.shields.io/github/stars/hhxpoint/solved-jepa.svg?style=social)](https://github.com/hhxpoint/solved-jepa)

**By hhxpoint** · [Repository][archive] · [README][archive-readme] · [arXiv script][arxiv-script]

A community archive of the December 13 announcement and the discussion that followed. It brings together a timeline, posts, screenshots, paper figures and results from INTACT and SADL. The included script fetches recent JEPA papers from arXiv.

<a name="jepa-watch"></a>

### jepa-watch [![GitHub stars](https://img.shields.io/github/stars/hcpdf/jepa-watch.svg?style=social)](https://github.com/hcpdf/jepa-watch)

**By hcpdf** · [Repository][watch] · [Setup guide][watch-readme] · [Workflow][watch-workflow]

A GitHub Actions workflow that tracks Junhan Sun’s public releases. It sends DingTalk notifications for new GitHub repositories or pushes, new Hugging Face models or datasets, and new arXiv papers listing Sun as an author.

<a name="junhan-sun-jepa"></a>

### junhan_sun_jepa [![GitHub stars](https://img.shields.io/github/stars/ThePeeps191/junhan_sun_jepa.svg?style=social)](https://github.com/ThePeeps191/junhan_sun_jepa)

**By ThePeeps191** · [Repository][junhan-sun-jepa] · [README][junhan-sun-jepa-readme] · [Page source][junhan-sun-jepa-source]

> A one-page summary of Junhan Sun's December 2026 claim to have "completely solved" JEPA: what he said, what leaked, what the unofficial code shows, and what is still missing.

The author marks paraphrased chat messages as unverified.

## Discussion on X

December 2026 · Beijing time · [X topic][topic]

| UTC+8 | Author | Discussion |
| :--- | :--- | :--- |
| Dec 13<br>22:39 | Junhan Sun | [Announced][sun] that he had solved JEPA, mentioned the multimodal era and promised to open-source the work. |
| Dec 14<br>04:36 | Yann LeCun | [Replied to Sun][eyes] with 👀. |
| Dec 14<br>19:02 | Yann LeCun | In a [reply to another user in the same thread][wait], LeCun wrote, “We'll see the results.” |

> **Reported reaction** · According to [X榜单’s December 14 summary][zhao-report], Hao Zhao described the results as strong. As of December 15, we could not verify a direct public statement from either advisor about the announcement.

## Contributing

Have a community experiment, resource, tracker or official release update related to [Sun’s announcement][sun]? Send a pull request or share the source in [Issues](https://github.com/Tesla-SHT/awesome-solved-jepa/issues). **Negative results are welcome.**

**How to contribute via pull request**

1. **Fork** this repository and create a branch. Check [open pull requests](https://github.com/Tesla-SHT/awesome-solved-jepa/pulls) for duplicates.
2. **Edit** `README.md` and `README.zh-CN.md` using the [contribution guide](CONTRIBUTING.md). Credit the authors, use their description and pin original media to a commit.
3. **[Open a pull request](https://github.com/Tesla-SHT/awesome-solved-jepa/compare)** against `main`. Link the source and explain how it relates to the announcement.

<p align="center"><b><a href="#awesome-solved-jepa">Back to top ↑</a> · <a href="https://github.com/Tesla-SHT/awesome-solved-jepa/compare">Open a PR</a></b></p>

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
