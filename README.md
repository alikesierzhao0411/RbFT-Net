<h1 align="center">RbFT-Net: Rectify-Before-Fuse Temporal Radar Anchors for 4D Radar–Camera Depth Completion</h1>

<p align="center">
  <strong>🎉 Accepted to AAAI 2027 — Oral Presentation</strong>
</p>

<p align="center">
  Wentao Zhao, Shouxuan Wu, Yongtao Chen, Tianchen Deng, Yuyang Zhang, Jingchuan Wang
</p>

<p align="center">
  Shanghai Jiao Tong University · Beijing Jiaotong University
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AAAI%202027-Oral-blue?style=flat-square" alt="AAAI 2027 Oral">
  <img src="https://img.shields.io/badge/Release-In%20Preparation-orange?style=flat-square" alt="Release in preparation">
</p>

**Official repository for RbFT-Net.** This work has been accepted to the AAAI 2027 Main Technical Track and selected for an **oral presentation** in Montréal, Canada.

> Our newly collected 4D radar–camera–LiDAR dataset will be released first, followed by the RbFT-Net code and pretrained models. Stay tuned!

<p align="center">
  <img src="assets/performance.png" width="95%" alt="Depth accuracy and model size comparison on ZJU-4DRadarCam">
</p>
<p align="center"><em>Accuracy and model parameter comparison on ZJU-4DRadarCam (0–70 m). Bubble area denotes parameter count.</em></p>

## Overview

RbFT-Net is an end-to-end framework for **independent multi-frame 4D radar–camera depth completion**. It directly predicts dense metric depth from RGB images and temporal radar observations, without requiring an auxiliary monocular depth estimation model.

Accumulating radar frames increases the density of metric observations, but also introduces temporal misalignment, dynamic-object interference, and unreliable radar returns. RbFT-Net follows a **rectify-before-fuse** strategy: rather than assuming accumulated radar measurements are accurate, it treats them as noisy temporal anchor candidates.

- **Image-conditioned radar anchor rectification:** jointly corrects the image-plane locations and metric depths of temporal radar anchors while estimating their pointwise reliability.
- **Reliability-aware propagation:** selects visually compatible rectified anchors and adaptively weights their contributions, suppressing unreliable measurements during dense depth propagation.
- **Efficient multi-modal fusion:** produces dense metric depth without relying on a separate monocular depth model or explicit ego-motion warping.

## Highlights

- **Strong independent depth completion:** outperforms the evaluated independent methods across the reported ZJU-4DRadarCam metrics and evaluation ranges, while remaining competitive with plug-in methods.
- **Accuracy–efficiency trade-off:** achieves 44.20M parameters and 44.88 FPS on an RTX PRO 5000 while processing five radar frames.
- **Cross-platform generalization and adaptation:** on our newly collected dataset, three-epoch adaptation on the target-domain validation split (approximately 10% of the training-set size) reduces MAE and RMSE by **67.8%** and **56.1%**, respectively, relative to zero-shot inference.

## Release roadmap

- [x] AAAI 2027 paper accepted and selected for oral presentation.
- [x] [arXiv preprint](https://arxiv.org/abs/2608.13102).
- [ ] Updated paper and supplementary material.
- [ ] Release of our newly collected 4D radar–camera–LiDAR dataset and its documentation.
- [ ] Release of the RbFT-Net implementation and environment setup.
- [ ] Pretrained checkpoints and inference examples.
- [ ] Training and evaluation configurations.
- [ ] Dataset preparation instructions for ZJU-4DRadarCam.

Release details will be updated here as materials become available.

## Citation

If you find our work useful, please cite our [arXiv preprint](https://arxiv.org/abs/2608.13102):

```bibtex
@article{zhao2026rbftnet,
  title   = {{RbFT-Net}: Rectify-Before-Fuse Temporal Radar Anchors for {4D} Radar--Camera Depth Completion},
  author  = {Zhao, Wentao and Wu, Shouxuan and Chen, Yongtao and Deng, Tianchen and Zhang, Yuyang and Wang, Jingchuan},
  journal = {arXiv preprint arXiv:2608.13102},
  year    = {2026}
}
```
