# SG-Lane: Score-Geometric Alignment and Selective Local Refinement for Accurate Lane Detection

[![arXiv](https://img.shields.io/badge/arXiv-2605.23327-333333?labelColor=b31b1b&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2605.23327)

Paper: [arXiv:2605.23327](https://arxiv.org/abs/2605.23327) (earlier version).

## Idea

SG-Lane improves candidate selection and local geometric fitting in anchor-based lane detection through two complementary modules:

- **Score-Geometric Alignment (SGA)** combines classification confidence with predicted geometric fidelity to guide candidate filtering and Non-Maximum Suppression (NMS) ranking.
- **Selective Local Refinement (SLR)** predicts gated point-wise residuals from ordered RoI features to correct local fitting errors, particularly in highly curved and distant-view lane segments.

## Highlights

- **CULane:** achieves **81.46% F1@50** and **65.01% F1@75** with DLA34.
- **CurveLanes:** achieves **87.35% F1@50** and **69.97% F1@75** with RepViT-M1.5.
- **Distant-view detection:** compared with CLRerNet in the Top 1/3 view, improves **mF1 by 17.02 percentage points** on the CULane Curve subset and **F1@50 by 14.03 percentage points** on CurveLanes.

## Qualitative Comparison

Columns are Ground-Truth, CLRerNet, and **SG-Lane (Ours)**.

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

The full runnable SG-Lane code will be released publicly once the paper is accepted for publication.# SG-Lane: Score-Geometric Alignment and Selective Local Refinement for Accurate Lane Detection

[![arXiv](https://img.shields.io/badge/arXiv-2605.23327-333333?labelColor=b31b1b&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2605.23327)

Paper: [arXiv:2605.23327](https://arxiv.org/abs/2605.23327) (earlier version).

## Idea

SG-Lane improves candidate selection and local geometric fitting in anchor-based lane detection through two complementary modules:

- **Score-Geometric Alignment (SGA)** combines classification confidence with predicted geometric fidelity to guide candidate filtering and Non-Maximum Suppression (NMS) ranking.
- **Selective Local Refinement (SLR)** predicts gated point-wise residuals from ordered RoI features to correct local fitting errors, particularly in highly curved and distant-view lane segments.

## Highlights

- **CULane:** achieves **81.46% F1@50** and **65.01% F1@75** with DLA34.
- **CurveLanes:** achieves **87.35% F1@50** and **69.97% F1@75** with RepViT-M1.5.
- **Distant-view detection:** compared with CLRerNet in the Top 1/3 view, improves **mF1 by 17.02 percentage points** on the CULane Curve subset and **F1@50 by 14.03 percentage points** on CurveLanes.

## Qualitative Comparison

Columns are Ground-Truth, CLRerNet, and **SG-Lane (Ours)**.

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

The full runnable SG-Lane code will be released publicly once the paper is accepted for publication.
