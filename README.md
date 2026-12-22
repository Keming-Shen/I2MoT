<div align="center">

<h1><strong>Think with Motion: A Unified Understanding and Generation Framework for Individual and Interactive Human Motion</strong></h1>

<p align="center">
  <a href="https://scholar.google.com/citations?user=e5YyAxcAAAAJ" target="_blank">Keming Shen</a><sup>1*</sup>&emsp;
  Xiaofeng Tan<sup>2*</sup>&emsp;
  Bizhu Wu<sup>1,3</sup>&emsp;
  Wanjiang Weng<sup>2</sup>&emsp;
  Zehai Niu<sup>1</sup>&emsp;
  Hongsong Wang<sup>2&dagger;</sup>&emsp;
  Linlin Shen<sup>1,3&dagger;</sup>
  <br>
  <sup>1</sup>Shenzhen University&emsp;
  <sup>2</sup>Southeast University&emsp;
  <sup>3</sup>University of Nottingham Ningbo China
  <br>
  <sup>*</sup>Equal Contribution&emsp;&emsp;<sup>&dagger;</sup>Corresponding Authors
</p>

<p align="center">
  <a href="https://openreview.net/forum?id=En7eV0AnzL">
    <img src="https://img.shields.io/badge/ICLR-2027-blue?style=flat" alt="ICLR 2027">
  </a>
  <a href="https://openreview.net/forum?id=En7eV0AnzL">
    <img src="https://img.shields.io/badge/OpenReview-Paper-8c1b13?style=flat" alt="OpenReview Paper">
  </a>
  <a href="https://openreview.net/pdf?id=En7eV0AnzL">
    <img src="https://img.shields.io/badge/Paper-PDF-yellow?style=flat" alt="Paper PDF">
  </a>
  <a href="https://keming-shen.github.io/projects/I2MoT/">
    <img src="https://img.shields.io/badge/Project-Page-green?style=flat&logo=Google%20chrome&logoColor=green" alt="Project Page">
  </a>
  <img src="https://img.shields.io/badge/arXiv-Coming%20Soon-lightgrey?style=flat&logo=arXiv&logoColor=white" alt="arXiv Coming Soon">
</p>

</div>

How can a **single unified model** understand and generate both **individual** and **interactive** 3D human motions without sacrificing language reasoning or suffering from cross-task interference?

> **TL;DR:** We propose **I²MoT** (*Individual and Interactive Mixture-of-Transformers*), a simple and unified framework for individual and interactive human motion understanding (M2T) and generation (T2M). By combining a **Compositional Motion–Relation Representation (CMR)**, a **Task-Specific Mixture-of-Transformers** with a **frozen LLM backbone** (`Qwen3.5-0.8B`), and **motion-grounded participant-first Chain-of-Thought (CoT)** supervision, a single I²MoT checkpoint achieves strong performance across both **HumanML3D** and **InterHuman**.

<div align="center">
  <img src="static/images/pipeline.png" alt="I2MoT Architecture Pipeline" style="max-width: 100%; height: auto;" />
</div>

## 📣 News
- **[2026/12]** Our paper **"Think with Motion (I²MoT)"** has been accepted by **ICLR 2027**! 🎉
- **[2026/12]** The [Project Page](https://keming-shen.github.io/projects/I2MoT/) (with interactive qualitative video comparisons) is now live!
- **[2026/12]** The paper is available on [OpenReview](https://openreview.net/forum?id=En7eV0AnzL).
- **[Coming Soon]** Camera-ready paper (arXiv), official codebase, pretrained checkpoints, and verified participant-level InterHuman annotations are currently being cleaned up and will be released soon.

## 📆 Release Plan
- [x] Release paper on OpenReview and [Project Page](https://keming-shen.github.io/projects/I2MoT/).
- [ ] Release camera-ready preprint on arXiv *(TBD)*.
- [ ] Release the verified **participant-level InterHuman annotations** (6,217 pairs) and annotation pipeline scripts *(Coming Soon)*.
- [ ] Release **I²MoT** codebase *(Coming Soon)*:
  - [ ] Environment setup & data preparation scripts.
  - [ ] Shared Motion VAE & unified I²MoT pretrained checkpoints.
  - [ ] Inference & visualization scripts (individual & interactive T2M / M2T).
  - [ ] Training scripts (CMR rectified flow + task-specific MoT + participant-first CoT).
  - [ ] Evaluation scripts for HumanML3D and InterHuman.

## 💡 Overview

<div align="center">
  <img src="static/images/teaser.png" alt="Motion Modeling Paradigms Comparison" style="max-width: 100%; height: auto;" />
</div>

1. **Compositional Motion–Relation Representation (CMR):** Factorizes both single-person and two-person motions into HumanML3D-compatible 263-D participant-local continuous VAE latents plus an explicit continuous initial spatial relation $\mathbf{r} = [\Delta\theta/2, \Delta x, \Delta z] \in \mathbb{R}^3$, jointly denoised via conditional rectified flow without discrete spatial-bin quantization.
2. **Task-Specific Mixture-of-Transformers (I²MoT):** Couples a frozen pretrained language backbone (`Qwen3.5-0.8B`) with dedicated parameter-independent generation ($\theta_{\mathrm{G}}$) and understanding ($\theta_{\mathrm{U}}$) motion experts sharing a cross-modal interface ($\theta_{\mathrm{I}}$), preventing cross-task gradient interference while preserving native LLM capabilities.
3. **Motion-Grounded Participant-First CoT Supervision:** Augments InterHuman with multi-view VLM-generated, Qwen3-235B and human-verified participant descriptions (6,217 pairs). Supervising M2T to articulate each participant's action prior to the interaction summary enriches role-disentangled features in $\theta_{\mathrm{I}}$ and improves T2M synthesis—while T2M inference remains conditioned solely on the global caption.

### Unified Four-Task Performance Highlights

A **single unified I²MoT checkpoint** evaluated without task-specific fine-tuning:

| Benchmark | Task | Key Metrics |
| :--- | :---: | :--- |
| **HumanML3D** | T2M | FID **0.107** · R@1 **0.561** · R@3 **0.843** · MM-Dist **2.552** |
| **InterHuman** | T2M | FID **5.091** · R@2 **0.661** · R@3 **0.749** · 62% lower joint-jerk gap vs. TIMotion |
| **HumanML3D** | M2T | BLEU-4 **23.83** · ROUGE-L **47.74** · CIDEr **94.48** · BERTScore **36.21** |
| **InterHuman** | M2T | BLEU-4 **13.62** · ROUGE-L **35.42** · CIDEr **29.47** · Participant CIDEr **32.1** |

## 🛠️ Getting Started

> **Coming Soon / TBD:** We are currently organizing and verifying the codebase, pretrained checkpoints, and participant-level InterHuman annotations for public release. Please stay tuned and star ⭐ this repository for updates!

## 🙏 Acknowledgement

This work builds upon many great open-source projects and benchmarks in human motion modeling and multimodal LLMs—thank you to all authors for sharing their code and datasets!

- [HumanML3D](https://github.com/EricGuo5513/HumanML3D)
- [InterHuman / InterGen](https://github.com/tr3e/InterGen)
- [MotionLCM](https://github.com/Dai-Wenxun/MotionLCM)
- [MotionGPT3](https://github.com/OpenMotionLab/MotionGPT3)
- [Qwen3 / Qwen3.5](https://github.com/QwenLM/Qwen3)

## 📝 Citation

If you find **I²MoT** helpful for your research, please consider citing our paper and starring this repository ⭐.

```bibtex
@inproceedings{shen2027i2mot,
  title     = {Think with Motion: A Unified Understanding and Generation Framework for Individual and Interactive Human Motion},
  author    = {Shen, Keming and Tan, Xiaofeng and Wu, Bizhu and Weng, Wanjiang and Niu, Zehai and Wang, Hongsong and Shen, Linlin},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2027},
  url       = {https://openreview.net/forum?id=En7eV0AnzL}
}
```
