# Dataset Setup Guide

This project uses three publicly available retinal fundus datasets. Raw images and clinical spreadsheets are **not** included in this repository; please obtain them from their official sources and arrange them as shown below.

## 1. Official Sources & Licenses

1. **REFUGE** (1,200 eyes: 400 Train / 400 Val / 400 Test)  
   - Reference: Orlando et al., *Medical Image Analysis* 59, 101570 (2020).
   - Used strictly as: `Training400` (+ ORIGA) for training/checkpoint selection, `Validation400` exclusively for in-domain split-conformal calibration, and `Test400` for final in-domain evaluation.

2. **ORIGA-light** (650 eyes)  
   - Reference: Zhang et al., *IEEE EMBC* (2010).
   - Combined with `REFUGE Training400` (1,050 eyes total) for Stage 1 and Stage 2 training.

3. **PAPILA** (488 eyes, 244 patients, dual-expert contours + clinical biometry)  
   - Reference: Kovalyk et al., *Scientific Data* 9, 291 (2022).  
   - Official repository: `https://figshare.com/articles/dataset/PAPILA/14798004`
   - **License notice:** PAPILA is distributed under **CC BY-NC-ND 3.0** (Non-Commercial, No-Derivatives). Do not redistribute modified or raw PAPILA images; archive only code and derived aggregate tables.

---

## 2. Expected Directory Layout

Update `DATA_ROOT` / `DRIVE_WORK_DIR` in the configuration cell at the top of each notebook to match your local or Google Colab directory:

```text
data/
├── PAPILA/
│   └── PapilaDB-PAPILA-.../
│       ├── ClinicalData/
│       │   ├── patient_data_od.xlsx
│       │   └── patient_data_os.xlsx
│       ├── ExpertsSegmentations/
│       │   └── Contours/
│       └── FundusImages/
│           └── *.jpg               # Only raw fundus images (488 total)
├── Refuge/
│   └── Refuge/
│       ├── Training400/
│       ├── Validation400/
│       └── Test400/
└── ORIGA/
    └── ORIGA/
        ├── Images/
        ├── Masks/
        └── OrigaList.csv
```

## 3. Data Integrity & Anti-Leakage Rules Enforced by the Notebooks

- **PAPILA raw image filter:** Only raw photographs in `FundusImages/*.jpg` are loaded (`len == 488`); contour-overlay images are explicitly excluded.
- **Patient-level isolation:** Every PAPILA split partitions by `patient_id`, ensuring `OD` and `OS` eyes of the same patient never appear in both adaptation/calibration and evaluation folds.
- **Pachymetry-corrected IOP:** Notebook `06_clinical_covariate_audit.ipynb` computes CCT-corrected IOP directly from the clinical spreadsheets using PAPILA Table 3 (Kovalyk et al., 2022).
