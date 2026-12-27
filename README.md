# Revisiting distribution-aware multi-label FixMatch on CheXpert

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25677777.svg)](https://doi.org/10.5281/zenodo.25677777)

Code and aggregated results for the paper

> B. S. Negara, *Revisiting Distribution-Aware Multi-Label FixMatch on CheXpert: Reproducibility, Rare Findings, and Prevalence Shift* (under review).

This is an independent re-implementation of ML-FixMatch with distribution alignment (DA) from Ihler et al., *Distribution-Aware Multi-Label FixMatch for Semi-Supervised Learning on CheXpert*, CVPR Workshops 2024. The original code and labeled subsets were not released.

- **Part A** reproduces the original comparison (supervised, ML-FixMatch without DA, and two readings of the DA rule) and adds positive pseudo-label diagnostics for seven rare findings.
- **Part B** resamples the unlabeled pool (rare-up, rare-down) and compares DA without a target, toward the labeled prior, and toward the true unlabeled prevalence (oracle).

## Contents

| Path | Description |
|---|---|
| `notebooks/E17_revisiting_dafm.ipynb` | Kaggle notebook for all 33 runs (BiT-M R50x1, 12,000 iterations, three seeds), with resume support across sessions and two GPU workers. |
| `notebooks/E17b_additional_analysis.ipynb` | CPU notebook: test AUC on the five competition findings, paired comparisons, patient-level bootstrap, label counts. |
| `results/E17/` | Aggregated results: one row per run (`E17_long.csv`), summary table, decision-rule verdicts (`E17_ringkasan.txt`), bootstrap intervals and configuration. |

## Data

CheXpert-v1.0-small must be obtained from the Stanford AIMI Center under its licence; no images or labels are redistributed here. The notebooks expect the Kaggle copy of CheXpert-v1.0-small and a file `split_and_prior.npz` with patient-level split indices (`idx_lab`, `idx_unl`, `idx_test`) into the frontal training images; the 5,000-image labeled sets are then drawn per seed inside the notebook. The split file is provided in `splits/split_and_prior.npz`; it contains only image indices (`idx_lab` 17,509, `idx_unl` 154,312, `idx_test` 19,206, by patient) into the frontal images of CheXpert-v1.0-small `train.csv` in file order, and the aggregate per-finding prevalence of each part. Upload this folder as a Kaggle dataset and add it as an input.

Label handling: uncertain labels (−1) are masked from the loss and all metrics; blank entries are treated as negative.

## Running

1. Create a Kaggle notebook from `notebooks/E17_revisiting_dafm.ipynb` (GPU T4 ×2, Internet on).
2. Add CheXpert-v1.0-small and a folder containing `split_and_prior.npz` as inputs.
3. *Save Version → Save & Run All*. One SSL run takes about 2.4 hours per GPU; all 33 runs need several sessions. To resume, add the previous output as an input and save a new version.
4. Download `E17_results.zip` from the notebook output.

Code comments are partly in Indonesian.

## Licence

Code: MIT (see `LICENSE`). Results are derived from CheXpert and are subject to its terms.
