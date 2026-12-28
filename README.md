# CACT-ML v6.1: Zero-Leakage Clinical Cascade with Asymmetric Mondrian Conformal Prediction

A unified, leakage-free machine learning and conformal risk-cascading pipeline for 30-day hospital readmission risk stratification, designed for Q1/Q2 biomedical informatics reproducibility.

## Key Methodological Highlights

- **Strict 4-Way Patient-Level Split (`patient_nbr`)**: `Train (55%)` / `Val (15%, early stopping, model & weight selection only)` / `Cal (15%, untouched calibration for Mondrian conformal quantiles)` / `Test (15%, held-out final reporting)` with zero patient overlap across splits.
- **No Test-Set Peeking**: Stage-2 model selection (`best_s2`) and ensemble simplex weights (`SLSQP` on log-loss) are optimized strictly on `Val`.
- **TRIPOD+AI Statistical Reporting**: Patient-level clustered bootstrap 95% CIs (1,000 resamples), paired DeLong tests (including ensemble vs. native CatBoost), and joint reporting of `ROC-AUC`, `PR-AUC`, `Brier`, `ECE`, `Calibration Slope`, `O/E`, and `Top-10% Caught`.
- **Exchangeability Sensitivity Check**: Conformal coverage evaluated on a deduplicated cohort (1 random encounter per unique patient in `Cal` and `Test`).
- **Collinearity-Free Tier-1 Bedside Model (10 Variables)**: Excludes `lace_proxy` to avoid multicollinearity with its components, exporting standardized/raw coefficients, odds ratios, intercepts, and decision thresholds (`q0`, `q1`).
- **Fairness & Clinical Utility Audits**: Subgroup fairness audit (gender, race, age), decision curve analysis (DCA) hooks, Pareto trade-offs, and age-cohort diagnostics.
- **Dataset 2 (UCI Heart Disease) Preprocessing Note**: Proper `OneHotEncoder` handling for nominal attributes (`cp`, `restecg`, `slope`, `thal`) is noted in the v6.1 design specification.

## Repository Structure

```text
.
├── notebooks/
│   └── CACT_ML_v6_1_Clinical_Cascade.ipynb
├── README.md
├── requirements.txt
└── LICENSE