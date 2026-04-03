# 🎯 Extending Gaussian Splatting SLAM to Stereo

> Extending monocular Gaussian-Splatting SLAM to stereo vision for improved depth estimation and 3D scene reconstruction.

**ESE6500 Final Project** · University of Pennsylvania  
*Ansh Soni · Michael Shao · Hema Priya · Gillian Wang*

---

## Overview

Simultaneous Localization and Mapping (SLAM) is a core problem in robotics — enabling autonomous agents to build a map of an unknown environment while estimating their own position within it. Recent advances in visual SLAM have leveraged **3D Gaussian Splatting (3DGS)** to produce high-fidelity scene reconstructions via differentiable rendering. However, most existing systems rely on monocular inputs, which suffer from scale ambiguity and poor depth estimation.

This project proposes extending Gaussian Splatting SLAM to **stereo camera inputs**, inspired by binocular human vision. By computing disparity maps from synchronized stereo image pairs, we directly estimate depth at each frame via stereo triangulation — significantly improving the initialization of 3D Gaussians and overall SLAM performance.

$$Z(x, y) = \frac{b \cdot f}{d(x, y)}$$

where $b$ is the stereo baseline, $f$ is the focal length, and $d(x,y)$ is the pixel disparity.

---

## Key Contributions

- **Stereo depth integration pipeline** — Extended the Gaussian Splatting SLAM framework to accept synchronized stereo image pairs as input, replacing monocular depth priors with direct geometric depth from triangulation
- **MoCha-Stereo integration** — Implemented the CVPR 2024 learning-based stereo matching model (Motif Channel Correlation Volume + REMP module) as a depth estimation backend within the SLAM pipeline
- **Classical stereo methods (BM & SGBM)** — Integrated Block Matching and Semi-Global Block Matching as traditional baselines, enabling a controlled comparison against the learning-based approach
- **Comparative evaluation** — Benchmarked all three methods on the EuRoC MAV dataset across pose estimation accuracy (ATE RMSE) and image reconstruction quality (MSE)

---

## Methods

We evaluated three stereo disparity estimation approaches as depth backends:

### 1. Block Matching (BM)
A local window-based classical method using Sum of Absolute Differences (SAD) as the matching cost. Computationally efficient but susceptible to errors in low-texture regions.

### 2. Semi-Global Block Matching (SGBM)
Improves upon BM by aggregating costs along multiple scan directions, minimizing a global energy function. Balances efficiency with spatial consistency.

$$E(D) = \sum_p \left( C(p, D_p) + \sum_{q \in \mathcal{N}_p} P_1 \cdot [|D_p - D_q| = 1] + P_2 \cdot [|D_p - D_q| > 1] \right)$$

### 3. MoCha-Stereo *(Learning-based, CVPR 2024)*
Uses Motif Channel Correlation Volumes (MCCV) and a Reconstruction Error Motif Penalty (REMP) module to recover fine edge details through frequency-domain feature matching. State-of-the-art on standard stereo benchmarks.

---

## Dataset

We used the **[EuRoC MAV Dataset](http://ijr.sagepub.com/content/early/2016/01/21/0278364915620033.abstract)** — a benchmark providing synchronized stereo images from a Micro Aerial Vehicle (MAV) with ground truth trajectories.

---

## Results

| Method | MSE (avg over 396 frames) |
|--------|--------------------------|
| **BM** | **247.839** ✅ |
| SGBM | 256.944 |
| MoCha-Stereo | 1081.679 ❌ |

### Key Findings

- **BM and SGBM both performed well**, closely tracking the ground truth trajectory with low pose estimation error and high-quality scene reconstructions
- **MoCha-Stereo significantly underperformed** despite being a SOTA model — the likely cause is its heavy reliance on color/photometric consistency, while the EuRoC dataset outputs **grayscale stereo images**, undermining the model's learned features
- SGBM reconstructions showed slight blurring compared to BM, consistent with its global smoothing behavior
- Classical methods proved more robust to lighting variation and textureless regions than the learning-based approach

> **Takeaway:** For SLAM systems requiring precise geometric priors in real-world conditions, classical stereo matching methods remain highly competitive — and in some cases outperform modern deep learning approaches.

---

## Discussion & Future Work

Our results challenge the assumption that newer learning-based stereo methods universally outperform classical approaches in downstream SLAM tasks. Deep stereo models trained on color-consistent benchmarks struggle with the grayscale, noisy imagery common in real robotics deployments.

Promising future directions include:
- **Hybrid pipelines** — applying learning-based refinement on top of SGBM outputs to combine structural robustness with expressive learned features
- **Domain adaptation** for deep stereo models to handle grayscale and low-light inputs
- **Loop closure integration** for large-scale environments

---

## References

1. Mildenhall et al., *NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis*, 2020
2. Sucar et al., *iMAP: Implicit Mapping and Positioning in Real-Time*, 2021
3. Zhu et al., *NICE-SLAM: Neural Implicit Scalable Encoding for SLAM*, 2021
4. Matsuki et al., *Gaussian Splatting SLAM*, CVPR 2024 — [[arXiv]](https://arxiv.org/abs/2312.06741)
5. Chen et al., *MoCha-Stereo: Motif Channel Attention Network for Stereo Matching*, CVPR 2024
6. Guo et al., *Group-Wise Correlation Stereo Network*, 2019
7. Burri et al., *The EuRoC Micro Aerial Vehicle Datasets*, IJRR 2016

---

## Authors

| Name | Email |
|------|-------|
| Ansh Soni | anshsoni@sas.upenn.edu |
| Michael Shao | michlsha@seas.upenn.edu |
| Hema Priya | phema@seas.upenn.edu |
| Gillian Wang | gillianw@seas.upenn.edu |

---

*University of Pennsylvania · ESE6500 · Final Project*
