# MIMIC-IV 30-Day Hospital Readmission

Exploratory analysis of 30-day hospital readmission risk using MIMIC-IV,
building toward a predictive model with explainable risk drivers.

**Status:** EDA complete, modeling in progress.

- **Findings summary:** [`EDA_SUMMARY.md`](./EDA_SUMMARY.md)
- **Full analysis notebook:** [`notebooks/mimiciv_readmission_eda.ipynb`](./notebooks/mimiciv_readmission_eda.ipynb)
- **Write-up:** [What 528,000 Hospital Admissions Taught Me About Readmission Risk](https://medium.com/@theinvestorq/what-528-000-hospital-admissions-taught-me-about-readmission-risk-b1d89d222d10) (Medium)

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

## Next

A modeling notebook (XGBoost / Random Forest with SHAP explainability) built
on this cohort, with a companion write-up.
