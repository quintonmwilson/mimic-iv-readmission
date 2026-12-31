# MIMIC-IV 30-Day Hospital Readmission

Exploratory analysis and a predictive model of 30-day hospital readmission risk
using MIMIC-IV, with explainable risk drivers.

**Status:** EDA and modeling complete.

- **Findings summary:** [`EDA_SUMMARY.md`](./EDA_SUMMARY.md)
- **Full analysis notebook:** [`notebooks/mimiciv_readmission_eda.ipynb`](./notebooks/mimiciv_readmission_eda.ipynb)
- **Modeling notebook (XGBoost, calibration, SHAP, neural-net challenger):** [`notebooks/mimiciv_readmission_xgboost_nn.ipynb`](./notebooks/mimiciv_readmission_xgboost_nn.ipynb)
- **EDA write-up:** [What 528,000 Hospital Admissions Taught Me About Readmission Risk](https://medium.com/@theinvestorq/what-528-000-hospital-admissions-taught-me-about-readmission-risk-b1d89d222d10) (Medium)
- **Modeling write-up:** [Predicting 30-Day Hospital Readmissions: What 528,000 Admissions Say About Which Signals Matter](https://medium.com/@theinvestorq/predicting-30-day-hospital-readmissions-what-528-000-admissions-say-about-which-signals-matter-a4f2788c3f35) (Medium)

## Data and Governance

**This repository does not contain, and will never contain, MIMIC-IV data.**
MIMIC-IV is credentialed-access clinical data distributed through
[PhysioNet](https://physionet.org/), requiring CITI "Data or Specimens Only
Research" human-subjects training and a signed Data Use Agreement. It is
de-identified to the HIPAA Safe Harbor standard; this project treats it with
that same level of care regardless — only aggregate counts and rates (no
patient-level data) ever appear in this repo, its notebooks, or linked
write-ups, and any group below a minimum size threshold (200 admissions) is
suppressed rather than reported.

To reproduce this analysis, obtain your own credentialed PhysioNet access to
MIMIC-IV and set a local data directory — see the notebook's setup cell.

## Citation

```
Johnson, A., Bulgarelli, L., Pollard, T., Gow, B., Moody, B., Horng, S., Celi, L. A.,
& Mark, R. (2024). MIMIC-IV (version 3.1). PhysioNet. RRID:SCR_007345.
https://doi.org/10.13026/kpb9-mt58

Johnson, A.E.W., Bulgarelli, L., Pollard, T., Horng, S., Celi, L.A., Mark, R.G. (2023).
MIMIC-IV, a freely accessible electronic health record dataset. Scientific Data, 10, 1.

Goldberger, A.L., et al. (2000). PhysioBank, PhysioToolkit, and PhysioNet:
components of a new research resource for complex physiologic signals.
Circulation, 101(23), e215–e220.
```

## Modeling Results

Time-based, patient-level split: trained on admissions from 2008 to 2016, tested on
2017 to 2022 (107,047 admissions, 18.3% readmitted; no patient appears in both sets).
All figures below are aggregate; groups under 200 admissions are suppressed.

| Model | Test AUROC | Test AUPRC |
|---|---|---|
| Logistic regression | 0.724 | 0.393 |
| XGBoost (calibrated) | 0.750 (95% CI 0.745 to 0.754) | 0.439 |
| Neural net (5-seed average) | 0.751 | 0.445 |
| XGBoost + neural net blend | 0.753 (+0.0030 vs XGBoost, CI +0.0025 to +0.0037) | 0.447 |

- Calibration: class weighting inflated raw scores (mean 27.7% vs 18.3% observed); isotonic
  recalibration on out-of-fold training predictions fixed it (Brier 0.1380 to 0.1277).
- Feature groups: primary diagnosis contributes most (0.0163 AUROC), then prior utilization (0.0091).
- Flagging the top 10% of predicted risk gives 53% precision and captures 29% of readmissions.
- Race and insurance: almost all of the race effect comes from the "Unknown" category (7% observed
  readmission), which looks like a data-recording pattern, not a patient difference.
- Limits: one medical center, one temporal holdout that includes the pandemic years, and readmissions
  elsewhere are not captured. Not a validated clinical tool.

Figures are in [`assets/modeling/`](./assets/modeling/). Trained models and run caches are
excluded from the repository by design.
