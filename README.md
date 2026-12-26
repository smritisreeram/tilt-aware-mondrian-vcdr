# Tilt-Aware Mondrian Conformal Prediction for Glaucoma Cup-to-Disc Ratio Estimation

Official code repository for **Tilt-Aware Mondrian Conformal Prediction for Glaucoma Cup-to-Disc Ratio Estimation** (Smriti Sreeram).

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-EE4C2C.svg)](https://pytorch.org/)

> **Project Page:** Built in [`docs/`](docs/index.html) (enable GitHub Pages from `main` → `/docs`)

---

## Overview

Automated vertical cup-to-disc ratio (**vCDR**) estimation from 2D color fundus photographs typically reports dataset-average accuracy without subgroup-valid uncertainty intervals. We evaluate a two-stage disc-cropped `SegFormer (mit-b2)` pipeline trained on **REFUGE + ORIGA** and evaluated on **PAPILA** (488 eyes, 244 patients, dual-expert contours, and 10 ocular/clinical covariates) under both zero-shot inference and strictly patient-isolated 20% domain adaptation (196 unseen holdout patients, 392 eyes).

### Key Findings

| Finding | Metric | Result |
|---|---|---|
| **Domain Adaptation** | Holdout vCDR MAE (Zero-Shot → Fine-Tuned) | `0.1961 → 0.0611` (`-68.8%`) |
| **Axial Length vs. Disc Tilt** | Correlation between AL and 2D disc ovality | $r = +0.013$, $p = 0.771$ (orthogonal) |
| **Tilted Disc Error Penalty** | Fine-tuned MAE on tilted ($\ge 1.20$) vs. non-tilted | `0.0914 vs. 0.0580` ($+0.0334$, $p = 0.0024$) |
| **Human Disagreement Floor** | Expert disagreement on tilted vs. non-tilted | `0.0313 vs. 0.0348` ($p = 0.704$; AI is $2.81\times$–$4.61\times$ higher) |
| **Pooled Conformal Failure** | Coverage on tilted / severe tilt ($\ge 1.30$) at $\alpha = 0.10$ | `79.71%` / `50.50%` |
| **Tilt-Aware Mondrian** | Coverage on tilted / severe tilt (Adaptive-Tail) | **`90.69%`** / **`92.60%`** |
| **Non-Tilted Efficiency** | Interval width on non-tilted majority | `0.2817 → 0.2676` (narrower) |
| **One-Sided Referral Safety** | Missed $\text{vCDR} \ge 0.60$ referrals | `14.01% → 6.93%` (`-50.5%`, $p < 0.0001$) |
| **3-Zone Selective Triage** | Specialist review on tilted discs | `17.42% → 39.75%` ($>2\times$ escalation) |

---

## Repository Structure

```text
.
├── notebooks/
│   ├── 01_segformer_training_and_inference.ipynb
│   ├── 02_domain_adaptation_and_subgroup_analysis.ipynb
│   ├── 03_mondrian_conformal_calibration.ipynb
│   ├── 04_disc_tilt_validation_and_ablations.ipynb
│   ├── 05_clinical_referral_triage.ipynb
│   └── 06_clinical_covariate_audit.ipynb
├── DATA_SETUP.md
├── requirements.txt
├── CITATION.cff
├── LICENSE
└── README.md
```

---

## Notebook Pipeline (Execution Order)

Run the notebooks sequentially from `01` to `06`. Each stage writes cached CSV predictions and tables consumed by subsequent stages, preserving strict patient-level isolation (`OD` and `OS` of the same patient never cross split boundaries).

1. **`notebooks/01_segformer_training_and_inference.ipynb`**  
   Verifies PAPILA raw images and dual-expert contours, trains the two-stage disc-cropped `SegFormer (mit-b2)` on `REFUGE Train400 + ORIGA`, validates in-domain calibration on isolated `REFUGE Val400` / `Test400`, and runs zero-shot inference on all 488 PAPILA eyes.
2. **`notebooks/02_domain_adaptation_and_subgroup_analysis.ipynb`**  
   Fine-tunes Stage 2 on a patient-isolated 20% PAPILA fold (48 patients / 96 eyes), evaluates on the locked 80% holdout (196 patients / 392 eyes), and runs 10,000-iteration patient-clustered bootstraps, cluster-robust multivariable regressions, and paired Wilcoxon tests against the human disagreement floor.
3. **`notebooks/03_mondrian_conformal_calibration.ipynb`**  
   Compares pooled vs. Mondrian split-conformal prediction over 200 stratified patient-level splits across axial length, refractive myopia, and optic disc tilt, plus sensitivity checks across $\alpha \in \{0.05, 0.10, 0.20\}$, single-expert reference, and single-eye cohorts.
4. **`notebooks/04_disc_tilt_validation_and_ablations.ipynb`**  
   Validates the automated metadata-free `cv2.fitEllipse` tilt ratio against expert contours ($\rho = 0.6769$, AUROC $= 0.8464$), demonstrates 5-bin monotonic error rise, introduces **Adaptive-Tail Mondrian** for rare severe-tilt tails, and runs the 32-arm multi-factor ablation grid.
5. **`notebooks/05_clinical_referral_triage.ipynb`**  
   Evaluates one-sided signed conformal bounds, 3-zone selective triage (`Certain Defer` / `Specialist Review` / `Certain Refer`) at $\text{vCDR} \ge 0.60$, referral cutoff sweeps ($0.50$–$0.70$), and Decision Curve Analysis (DCA).
6. **`notebooks/06_clinical_covariate_audit.ipynb`**  
   Performs the full 10-covariate clinical audit (AL, CCT-corrected IOP via PAPILA Table 3, CCT, phakic/pseudophakic status, sex, VF\_MD, diagnosis, and age) via bootstrap disclosure correlations, cluster-robust OLS, exchangeable GEE, single-eye models, NaN-safe Wilcoxon tests, and subgroup conformal ablations.

---

## Setup & Installation

### Local Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

### Google Colab

All notebooks support Google Colab out of the box (including optional Google Drive mounting for persistent checkpoints and results). Place dataset archives in your Drive directory or local data directory as described in [DATA_SETUP.md](DATA_SETUP.md).

---

## Datasets

This repository contains **only code and documentation**. No raw medical images or dataset archives are redistributed here. See [DATA_SETUP.md](DATA_SETUP.md) for official download links, expected folder structure, and licensing terms (including PAPILA's **CC BY-NC-ND 3.0** license).

---

## Citation

If you find this work useful in your research, please cite:

```bibtex
@misc{sreeram2026tiltaware,
  title   = {Tilt-Aware Mondrian Conformal Prediction for Glaucoma Cup-to-Disc Ratio Estimation},
  author  = {Sreeram, Smriti},
  year    = {2026},
  note    = {Preprint Manuscript}
}
```

---

## License

Code in this repository is released under the [MIT License](LICENSE). Third-party fundus datasets (**REFUGE**, **ORIGA**, **PAPILA**) remain governed by their respective licenses.
