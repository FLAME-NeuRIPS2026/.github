<p align="center">
  <a href="https://flame-neurips2026.github.io/?ref=github-org"><img src="assets/banner.jpg" width="100%" alt="FLAME: Adaptive Mixture-of-Experts for Continual Multimodal Multi-Task Learning"></a>
</p>

<p align="center"><b>NeurIPS 2026</b></p>

<p align="center">
Xing Han<sup>1*</sup> · Shravan Chaudhari<sup>1*</sup> · Tanvi Ranade<sup>1</sup> · Rama Chellappa<sup>1</sup> · Suchi Saria<sup>1,2</sup><br>
<sup>1</sup>Johns Hopkins University · <sup>2</sup>Bayesian Health · <sup>*</sup>Equal contribution
</p>

<h3 align="center">
<a href="https://flame-neurips2026.github.io/?ref=github-org">Project page</a> ·
<a href="https://flame-neurips2026.github.io/arxiv/?ref=github-org">arXiv</a> ·
<a href="https://flame-neurips2026.github.io/code/?ref=github-org">Code</a> ·
<a href="https://flame-neurips2026.github.io/?ref=github-org#teaser">Teaser</a> ·
<a href="https://flame-neurips2026.github.io/video/?ref=github-org">5-minute video</a>
</h3>

<p align="center"><a href="https://flame-neurips2026.github.io/?ref=github-org#teaser"><img src="assets/teaser_thumb.jpg" width="760" alt="Watch the 2:20 teaser on the project page"></a></p>

## Overview

Clinical prediction tasks rarely use the same inputs, and after a model is deployed, new tasks keep arriving with combinations of data it has not seen. FLAME is a sparse mixture-of-experts model for this setting. It is trained once on many tasks with different combinations of modalities, then learns new tasks stage by stage with the same, fixed set of experts, without forgetting the tasks it already knows.

- **One router per modality.** Each modality type has its own router into one shared pool of experts, so tasks with any combination of modalities are handled by the same model.
- **Experts have unused capacity.** The inputs routed to an expert are low-rank, so the function it computes uses only a few directions of its weights.
- **Compress, stack, point (FLAME-CL).** Each new stage trains a fresh component for every expert, keeps its top 32 directions and freezes it on a stack. Each task reads the stack only up to its own stage, so forgetting is zero by construction.

<p align="center"><img src="assets/domains.jpg" width="100%" alt="Domains: healthcare (mortality, length of stay, phenotyping, readmission, breast cancer, Alzheimer's, and more) and beyond healthcare (dialogue, news, math, code, commonsense on OLMoE-1B-7B, and video plus audio, and more)"></p>

## Results

- **One model for nine clinical tasks**, at most 0.024 AUROC behind the best baseline trained for each task; trained once per dataset, within 0.01 on every task.
- **Zero forgetting on all four continual-learning task streams.** On the hardest one (eight tasks in three stages, mean ± std over three seeds):

| Method | Average AUROC ↑ | Forgetting ↓ | Parameters at inference |
|---|---:|---:|---:|
| **FLAME-CL** | **0.793 ± 0.002** | **0.000** | **74.6M** |
| EWC | 0.767 ± 0.006 | 0.051 ± 0.009 | 160.0M |
| SAME | 0.764 ± 0.006 | 0.026 ± 0.007 | 160.0M |
| TRGE | 0.757 ± 0.007 | 0.046 ± 0.010 | 160.9M |
| LwF | 0.743 ± 0.013 | 0.061 ± 0.022 | 160.1M |

- **Beyond healthcare.** On OLMoE-1B-7B, a mixture-of-experts language model learning five text tasks in sequence, FLAME-CL matches one adapter per task (28.0 against 28.1 on average) with zero forgetting and 3.7 times fewer parameters. On a stream that interleaves video–audio–text tasks with clinical ones, every task stays within 0.01 AUROC of its first-learned value.

More results, interactive charts and the theory are on the [project page](https://flame-neurips2026.github.io/?ref=github-org).

## Citation

```bibtex
@inproceedings{
han2026flame,
title={{FLAME}: Adaptive Mixture-of-Experts for Continual Multimodal Multi-Task Learning},
author={Xing Han and Shravan S Chaudhari and Tanvi Ranade and Rama Chellappa and Suchi Saria},
booktitle={The Fortieth Annual Conference on Neural Information Processing Systems},
year={2026},
url={https://openreview.net/forum?id=5NwsnKcAvg}
}
```
