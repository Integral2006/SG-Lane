# SG-Lane: Score-Geometry Alignment and Selective Local Refinement for Accurate Lane Detection

[![arXiv](https://img.shields.io/badge/arXiv-2605.23327-333333?labelColor=b31b1b&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2605.23327)

**Authors of the revised manuscript:** Richeng Xu, Tiancheng Wang, Hui Liu, Zhaolu Ding, Tianhui Zheng, Hanyu Xuan, Zhiliang Wu, and Guanghui Yue.

This repository accompanies **SG-Lane**, formerly **GFSR**. The revised manuscript clarifies the roles of geometric-quality scoring and local residual refinement and expands the experimental evaluation. The linked [arXiv preprint](https://arxiv.org/abs/2605.23327) currently retains the earlier GFSR title and author order.

## Overview

SG-Lane builds on CLRerNet to address score-geometry misalignment and residual local fitting errors in anchor-based lane detection. It combines two complementary modules:

- **Score-Geometry Alignment (SGA)** predicts geometric fidelity under continuous LaneIoU supervision. It combines this prediction with classification confidence to form the **Fidelity-Classification Score (FCS)** for threshold filtering and Non-Maximum Suppression (NMS) ranking.
- **Selective Local Refinement (SLR)** processes ordered RoI features before compression to predict gated point-wise lateral residuals. These residuals supplement the original regression offsets, allowing local geometric corrections at each refinement stage.

SGA retains CLRerNet's geometry-aware assignment and adds explicit fidelity prediction. The original regression head already predicts point-wise offsets; SLR provides a complementary residual path that preserves the sampling dimension through local decoding.

## Terminology in the Revision

| Earlier name | Revised name |
| --- | --- |
| GFSR | SG-Lane |
| LaneIoU-guided Confidence Calibration (LCC) | Score-Geometry Alignment (SGA) |
| Adaptive Gated Location Refinement (AGLR) | Selective Local Refinement (SLR) |
| Collaborative Reliability Index (CRI) | Fidelity-Classification Score (FCS) |

These names describe the corresponding framework and components in the revised manuscript. SGA emphasizes consistency between candidate scores and geometric quality; SLR identifies gated local residual correction. FCS names the classification confidence and geometric fidelity combined in the score.

## Method Details

At each training stage, the original regression offsets and SLR residuals first update the lane geometry. The updated candidates are then matched to ground-truth (GT) lanes again at that stage. Fidelity targets use the current-stage, post-SLR geometry: matched candidates receive LaneIoU and unmatched candidates receive zero. The targets are detached when computing the fidelity loss.

At inference, the final-stage classification confidence and fidelity are fused as

<p align="center">
<strong>FCS<sub>j</sub> = p&#770;<sub>j</sub><sup>&#42;</sup> [(1 − λ) + λq&#770;<sub>j</sub><sup>&#42;</sup>]</strong>
</p>

Here, p&#770;<sub>j</sub><sup>&#42;</sup> denotes final-stage classification confidence, and q&#770;<sub>j</sub><sup>&#42;</sup> denotes final-stage predicted geometric fidelity.

The setting λ = 0 gives classification-only scoring, while λ = 1 gives the direct product of classification confidence and fidelity. Intermediate values retain a direct classification contribution while introducing geometric-quality weighting. FCS is an adjustable scoring rule; the assignment-dependent fidelity prediction is not treated as a statistically calibrated probability.

| Setting | CULane | CurveLanes |
| --- | ---: | ---: |
| Fidelity loss weight | 0.7 | 1.0 |
| FCS fusion parameter λ | 0.6 | 0.4 |
| SLR attenuation exponent γ | 1.7 | 1.7 |

During training, SLR is applied at every refinement stage without fidelity-based attenuation.

During inference, only the final-stage SLR residual is scaled by the following factor:

<p align="center">
<strong>(1 − q&#770;<sub>j</sub><sup>&#42;</sup>)<sup>γ</sup></strong>
</p>

This factor uses the same stage's fidelity and is applied before the coordinate update. The original regression offsets are not scaled.

## Main Results

Scores are percentages. CULane results use its test set; CurveLanes results use its validation set.

| Dataset | Method | Backbone | F1@50 | F1@75 |
| --- | --- | --- | ---: | ---: |
| CULane | CLRerNet | DLA34 | 81.12 | 64.07 |
| CULane | **SG-Lane (Ours)** | DLA34 | **81.46** | **65.01** |
| CurveLanes | CLRerNet | DLA34 | 86.47 | 68.69 |
| CurveLanes | **SG-Lane (Ours)** | DLA34 | **87.03** | **69.27** |
| CurveLanes | **SG-Lane (Ours)** | RepViT-M1.5 | **87.35** | **69.97** |

### Distant-View Evaluation

Following [FENet](https://github.com/HanyangZhong/FENet), we evaluate distant-view detection using the Top 1/2 and Top 1/3 views.

Their vertical cutoffs are defined as follows:

- **Top 1/2 view:** y<sub>cut</sub> = ⌊3H<sub>v</sub>/4⌋.
- **Top 1/3 view:** y<sub>cut</sub> = ⌊2H<sub>v</sub>/3⌋.

Here, H<sub>v</sub> is the original image height, and y is measured downward from the image top. The fractions refer to the lower-half reference field of the original image.

For both predictions and GT, only lane points satisfying the following condition are retained:

<p align="center">
<strong>y &lt; y<sub>cut</sub></strong>
</p>

IoU and one-to-one matching are recomputed on the retained lane sections.

| Evaluation set | View | Metric | CLRerNet | SG-Lane | Gain (percentage points) |
| --- | --- | --- | ---: | ---: | ---: |
| CULane Curve subset | Top 1/2 | mF1 | 35.57 | 50.57 | +15.00 |
| CULane Curve subset | Top 1/3 | mF1 | 27.44 | 44.46 | +17.02 |
| CurveLanes validation set | Top 1/2 | F1@50 | 48.83 | 61.39 | +12.56 |
| CurveLanes validation set | Top 1/3 | F1@50 | 42.03 | 56.06 | +14.03 |

mF1 averages F1 over ten IoU thresholds from 0.50 to 0.95 in steps of 0.05.

## Qualitative Comparison

Columns are **Ground-Truth**, **CLRerNet**, and **SG-Lane (Ours)**. The figures label the third column as “Ours”.

### CULane Dataset

![CULane qualitative comparison across Normal, Crowd, Dazzle, Shadow, Noline, Arrow, Curve, Cross, and Night](figures/CULane.png)

### CurveLanes Dataset

![CurveLanes qualitative comparison of ground truth, CLRerNet, and SG-Lane](figures/CurveLanes.png)

## Video Demo

![Multi-lane highway with vehicles on the left](demo/1.gif)

![Congested interchange under a bridge](demo/2.gif)

![Highway beside a guardrail and crash barrels](demo/3.gif)

![Night urban road](demo/4.gif)

## Code Availability

This repository currently provides project information, qualitative comparisons, and video demos. The full runnable training and inference code will be released publicly once the paper is accepted for publication.

## Citation

The following citation records the currently available arXiv preprint. Its title and author order correspond to that earlier version; the revised manuscript's title and authors are listed above.

```bibtex
@misc{wang2026gfsr,
  title = {{GFSR}: Geometric Fidelity and Spatial Refinement for Reliable Lane Detection},
  author = {Wang, Tiancheng and Ding, Zhaolu and Xu, Richeng and Zheng, Tianhui and Liu, Hui and Xuan, Hanyu and Wu, Zhiliang and Yue, Guanghui},
  year = {2026},
  eprint = {2605.23327},
  archivePrefix = {arXiv},
  primaryClass = {cs.CV},
  url = {https://arxiv.org/abs/2605.23327}
}
```
