# How Large Is the Transformer Advantage? A Reproducibility and Leakage Audit of CNN and Swin Transformer Brain Tumor MRI Classification

**Authors:** Syed Muhammad Ali Kazim, M. Muzzammil, M. Soban Rafique  
**Affiliation:** Department of Computer Science, Faculty of Computing and Artificial Intelligence, Air University, Islamabad, Pakistan

---

## Overview

This repository contains the executed Jupyter notebooks for our reproducibility, architecture, and data-leakage audit of CNN vs. Swin Transformer models in brain tumor MRI classification.

### Key Findings
- **Reproducibility:** Swin-Tiny accuracy was approximately reproduced (`98.02%` and `98.78%` against `99.01%`), while scratch CNN results varied and the reference notebook applies a non-standard decision threshold.
- **Controlled Comparison:** Under a common training protocol across three random seeds, ImageNet-pretrained Swin-Tiny achieved `99.36 ± 0.29%` and ImageNet-pretrained ResNet-50 achieved `98.78 ± 0.53%`.
- **Duplicate & External Validation Audit:** In BRISC-2025 (used as external validation), `3,214` of `6,000` images were byte-identical to training images, and `93` of `1,311` official test images were byte-identical to training images. Removing suspected duplicates of test images from training lowered accuracy by `3.1` to `4.9` percentage points.
- **Patient-Wise vs. Slice-Wise Split:** On the 3-class Figshare dataset (`3,064` contrast-enhanced T1-weighted slices across `233` patient identifiers), slice-wise splitting yielded `3.4` to `4.0` percentage points higher accuracy than patient-wise splitting.

---

## Repository Contents

| Notebook | Description |
| :--- | :--- |
| `01_reproducibility_and_architecture_audit.ipynb` | Reproduction of the reference Swin-Tiny and scratch CNN baselines, common multi-seed training protocol (Swin-Tiny vs. ResNet-50), and overlap audit. |
| `02_deduplicated_and_patient_split_audit.ipynb` | Deduplicated benchmark evaluation (Part 3) and slice-wise vs. patient-wise split control experiment on the Figshare dataset (Part 4). |

---

## Datasets

All experiments use publicly available, de-identified MRI datasets:
1. **Kaggle Brain Tumor MRI Dataset (Version 1):** `5,712` training and `1,311` test images across 4 classes (glioma, meningioma, pituitary tumor, no tumor).
2. **BRISC-2025:** `6,000` images across the same 4 classes.
3. **Figshare Brain Tumor Dataset:** `3,064` contrast-enhanced T1-weighted slices across 3 tumor classes from `233` patient identifiers.

---

## Disclaimer

These notebooks and models are provided strictly for academic and reproducibility research. None of the trained models should be used for clinical diagnosis.
