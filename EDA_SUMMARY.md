# MIMIC-IV 30-Day Readmission — EDA Summary

Exploratory analysis of 30-day hospital readmissions using MIMIC-IV, ahead of a
companion modeling notebook/post. This document summarizes findings only —
see [`notebooks/mimiciv_readmission_eda.ipynb`](./notebooks/mimiciv_readmission_eda.ipynb)
for the full analysis and code.

## Data and Governance

**This repository does not contain, and will never contain, MIMIC-IV data.**

MIMIC-IV is a credentialed-access clinical database distributed through
[PhysioNet](https://physionet.org/). Using it requires:

- Completing CITI human-subjects research training ("Data or Specimens Only
  Research").
- Signing PhysioNet's Data Use Agreement for the MIMIC-IV project.

MIMIC-IV is de-identified to the HIPAA Safe Harbor standard, which places it
outside HIPAA's technical definition of protected health information — but
this project treats it with the same discipline as identifiable health data:

- Only aggregate counts and rates are reported anywhere in this repo (in the
  notebook outputs, in this document, and in any linked post). No
  patient-level rows, free-text notes, or identifiers are shown.
- A minimum group size of 200 admissions is enforced before any rate is
  reported on its own; smaller groups are folded into a broader category or
  suppressed.
- Code and documentation are shared here; the underlying `.csv.gz` files from
  PhysioNet are not, and should never be committed to this or any fork of
  this repository.

**To reproduce:** obtain your own credentialed PhysioNet access to MIMIC-IV,
place the `hosp/` module files under a local data directory, and set
`MIMIC_BASE_DIR` accordingly before running the notebook.

## Cohort

| Step | Admissions |
|---|---:|
| All admissions | 546,038 |
| − died in hospital | 12,029 |
| − discharged to hospice | 5,375 |
| **= Readmission cohort** | **528,634** |

528,634 admissions across 216,787 patients. Discharges against medical advice
(n=3,393) were kept in the cohort.

**30-day readmission rate: 20.5%** (19.1% excluding readmissions that were
themselves planned, e.g. a staged surgery or chemo cycle).

## Timing

- 8.8% of discharges are followed by a readmission within 7 days.
- 20.5% within 30 days.
- 31.1% within 90 days.
- 44.6% within 365 days.

Nearly half of all eventual one-year readmissions occur after the 30-day
mark — worth testing 60- and 90-day label windows in the modeling phase.

![Time to readmission and cumulative share readmitted](assets/timing.png)

## Strongest Signal: Prior Utilization

Prior hospital use is, by a wide margin, the strongest predictor found in
screening (univariate AUROC 0.648 for prior admissions in the last 365 days —
see [Feature Screening](#feature-screening) below).

| Prior admissions (365d) | n | 30-day readmission rate |
|---|---:|---:|
| 0 | 300,971 | ~14% |
| 1 | 102,130 | ~20% |
| 2 | 46,841 | ~27% |
| 3 | 26,054 | ~32% |
| 4–5 | 25,929 | ~39% |
| 6+ | 26,709 | ~56% |

![Readmission rate by prior utilization](assets/prior_util.png)

## Demographics (Case-Mix, Not Causal)

Differences below largely reflect underlying clinical case mix rather than a
direct demographic effect, and should be read that way:

- **Age:** non-linear — 17.8% (<30) → peak 22.7% (50–59) → 17.9% (90+).
- **Insurance:** Medicaid 23.6%, Medicare 21.8%, private 17.4%. Used here as
  an imperfect proxy for socioeconomic status; MIMIC-IV does not record
  income.
- **Race (grouped):** Black patients 23.5% vs. White patients 20.5% —
  consistent with disparities in post-discharge access to care documented
  in the broader readmissions literature.
- **Marital status:** divorced 23.5% (highest), married 18.5% (lowest).

## Diagnoses and Comorbidities

- Primary diagnosis ICD chapter is the strongest categorical predictor
  (Cramér's V 0.165). Mental & behavioral health, blood/immune disorders,
  and neoplasms carry the highest disease-driven rates; pregnancy &
  childbirth the lowest.
- Comorbidity count is monotonic: 17.5% (0 of 6 flagged conditions) → 29%
  (3+).
- Metastatic cancer (32.8%) and liver disease (31.5%) carry the largest
  individual comorbidity effects; diabetes, despite being the most common
  flagged condition (n=128,316), carries the smallest (22.8%).

## Mortality

In-hospital mortality is highest on the readmission encounter itself (2.85%
for ≤30-day readmissions vs. 2.40% first admissions, 1.75% >30-day
readmissions).

Among patients discharged alive, cumulative mortality over the following
year:

| Admission type | n | 1-year mortality |
|---|---:|---:|
| First admission | 218,103 | 7.3% |
| Readmission >30d | 209,542 | 13.4% |
| Readmission ≤30d | 106,364 | 19.1% |

![Post-discharge mortality by admission type](assets/mortality.png)

A 30-day readmission is a marker of a materially sicker patient population,
not just an administrative event.

## Feature Screening

Model-free univariate screening — AUROC for numeric features (0.5 = no
signal), Cramér's V for categorical features (0 = no association):

![Univariate feature screening](assets/feature_rank.png)

- Top numeric: `prior_adm_365d` (0.648), `prior_adm_total` (0.633),
  `prior_ed_180d` (0.618).
- Top categorical: `primary_chapter` (0.165), `discharge_location` (0.099),
  `admission_type` (0.095).
- `age` scores 0.500 (no signal) under this linear screen despite a real,
  non-linear relationship — a reminder that AUROC only captures monotonic
  effects; age should enter any model as a banded or tree-friendly feature.
- Near-duplicate numeric pairs (Spearman > 0.8): `n_unique_drugs` ↔
  `n_prescriptions` (0.97), `n_prescriptions` ↔ `los_days` (0.82). Keep one
  of each pair for linear models.

## Data Quality Notes

- 10 duplicate `hadm_id` values, 175 admissions with discharge before
  admission — dropped.
- 32 admissions with length of stay > 180 days (max 515.6 days) — capped or
  flagged, not dropped.
- 531 admissions missing a primary diagnosis — dropped.
- 25 admissions with a recorded date of death before the discharge date
  among patients coded as survivors — excluded from the mortality analysis
  specifically.

## Leakage Audit

Columns excluded from any future model input because they describe the
future relative to the prediction point or encode the outcome directly:
`next_admittime`, `next_admission_type`, `days_to_next`,
`readmit_30_unplanned`, `dod`, `deathtime`, `hospital_expire_flag`, plus
high-cardinality identifiers (`subject_id`, `hadm_id`, `admit_provider_id`).
See the notebook's `LEAKAGE_COLS` dict for the full list and rationale.

## Implications for Modeling

- Split by **patient**, not by admission (patient-level admission
  concentration would otherwise leak across folds).
- Use a **time-aware split** — readmission rate drifted from ~23.0%
  (earliest anchor-year group) to ~17.8% (most recent).
- Engineer prior-utilization features as first-class inputs.
- Keep `age` as a banded/non-linear feature.
- Build toward a standard comorbidity index (Charlson or Elixhauser) rather
  than the six hand-picked flags used in this EDA pass.
- Test 60- and 90-day label windows alongside the 30-day default.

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

---

*Next: a readmission model built on this cohort (notebook + write-up,
linked here once published).*
