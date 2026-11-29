# HistoMatch: Leveraging Contextual Information for Semi-Supervised Tumor Segmentation in Histopathology

[![Preprint](https://img.shields.io/badge/Preprint-2026-b31b1b.svg)](#)
[![Framework](https://img.shields.io/badge/PyTorch-Framework-ee4c2c.svg)](#)

**Authors:** [Vedant Dalimkar](mailto:vedant.dalimkar@airamatrix.com), [Nilanjan Chattopadhyay](mailto:nilanjan.chattopadhyay@airamatrix.com)
---

## Overview

**HistoMatch** is a semi-supervised semantic segmentation (SSSS) framework tailored for digital pathology whole-slide images (WSIs). Unlike natural images, tumor identification in histopathology relies on both fine-grained cellular morphology and broader tissue architecture. Existing patch-based SSSS methods suffer from limited local fields-of-view and rely on static confidence thresholds that reinforce noisy pseudo-labels.

HistoMatch resolves these bottlenecks through two core modules:
1. **Context-Aware Pseudo-Labeling (CAPL):** Uses an EMA teacher model to generate pseudo-labels from a $4\times$ larger high-context field-of-view ($2h \times 2h$) and center-crops them to supervise a local-patch student ($h \times h$). This distills global architectural context into the student with zero additional inference overhead.
2. **Reliable Pseudo-Label Selection (RPLS):** Combines **Mixup** on labeled images (for regularization and confidence calibration) with **quantile-based adaptive thresholding** (90th percentile per class) to filter out noisy pseudo-labels and prevent confirmation bias during self-training.
3. **Pathology-Specific Augmentation:** Replaces context-destroying natural-image augmentations (like random resized cropping) on labeled data with morphology-preserving geometric transformations (flips, $90^\circ$ rotations, and transposes).

---

## Architecture

<p align="center">
  <img src="assets/architecture.png" alt="HistoMatch Framework" width="850"/>
</p>

*Note: Place Figure 2 from the preprint into `assets/architecture.png`.*

---

## Quantitative Results

HistoMatch is evaluated using a **UNet with a ConvNeXt-Base backbone** across three benchmark histopathology datasets using mean Intersection-over-Union (**mIoU %**).

### Prostate Tumor Grading (PANDA Dataset)
*Evaluated on 1,250 WSIs (~20k patches) from the Radboud subset across 6 classes (background, tissue, benign glands, Gleason Grades 3–5).*

| Method | Backbone | 5% Labeled | 10% Labeled | 20% Labeled |
| :--- | :--- | :---: | :---: | :---: |
| XNet-V2 | XNet-V2 | 56.38 | 59.70 | 61.65 |
| FDCL | U-Net | 57.34 | 60.03 | 61.88 |
| CorrMatch | ConvNeXt-B | 61.41 | 63.99 | 65.43 |
| UniMatch-V2 | ConvNeXt-B | 61.45 | 63.07 | 65.12 |
| **HistoMatch (Ours)** | **ConvNeXt-B** | **64.71** | **66.88** | **68.95** |
| *Supervised Baseline* | *ConvNeXt-B* | — | — | *73.76* |

### Colorectal Gland Segmentation (GlaS & CRAG Datasets)
*Averaged over 3-fold cross-validation.*

| Method | Backbone | GlaS (10%) | GlaS (20%) | CRAG (10%) | CRAG (20%) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| XNet-V2 | XNet-V2 | 83.80 ± 3.08 | 85.96 ± 1.75 | 75.45 ± 1.84 | 77.80 ± 3.03 |
| FDCL | U-Net | 83.05 ± 2.81 | 87.11 ± 0.22 | 72.39 ± 6.97 | 78.23 ± 4.79 |
| Semi-MoE | U-Net | 81.73 ± 1.76 | 84.41 ± 3.12 | 71.82 ± 3.27 | 77.06 ± 4.06 |
| TopoSemiSeg | ConvNeXt-B | 86.47 ± 2.70 | 87.55 ± 3.05 | 77.43 ± 1.48 | 79.66 ± 1.18 |
| CorrMatch | ConvNeXt-B | 80.74 ± 1.74 | 82.01 ± 1.16 | 72.71 ± 2.43 | 76.41 ± 3.67 |
| UniMatch-V2 | ConvNeXt-B | 88.19 ± 2.57 | 89.15 ± 2.56 | 80.65 ± 2.03 | 83.34 ± 2.17 |
| **HistoMatch (Ours)** | **ConvNeXt-B** | **88.37 ± 2.05** | **89.76 ± 1.77** | **82.55 ± 0.99** | **85.41 ± 1.73** |
| *Supervised Baseline* | *ConvNeXt-B* | — | *90.48* | — | *90.63* |

---

 
