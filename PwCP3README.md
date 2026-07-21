# Project 3: Spearman Correlation Analysis
### Staff Fear Rate × Youth Trust in Staff
**PwC AI-Powered Nonprofit Consulting & Data Analytics Externship × CIYJ**
*Pooja Patil — M.P.H. in Biostatistics, Columbia University*

---

## Overview

This project examines whether facilities where a higher proportion of staff report fearing for their safety also tend to have lower levels of youth trust in staff. The analysis draws on two separate CIYJ climate surveys — a Staff Climate Survey and a Youth Climate Survey — and is conducted at the facility level across two collection periods (April 2025 and October 2025).

---

## Research Question

> **When staff feel unsafe, do youth trust them less?**

- **Staff Survey:** *Did you fear for your safety in the last 6 months?*
- **Youth Survey:** *Do you trust the staff at this facility?*
- **Feedback Addition:** Staffing variables from the Administrative Form (total staff headcount and budgeted youth capacity)

---

## Dataset

Data originates from three CIYJ survey files provided through the externship program:

| File | Sheet | Key Variable |
|------|-------|-------------|
| `Staff Climate_StaffClimate_CodeBook.xlsx` | StaffClimate | `HaveYouFearedForSafety` (Yes/No) |
| `Youth Climate_YouthClimate_CodeBook.xlsx` | YouthClimate | `TrustStaffAtTheFacility` (Yes/Sometimes/No) |
| `AdminForm_AdministrativeForm_CodeBook.xlsx` | AdministrativeForm | `BudgetedCapacity`, staff demographic columns |

**Raw data is not included in this repository** as it is proprietary to CIYJ. To reproduce this analysis, place the three Excel files in a Google Drive folder and update `DATA_DIR` in the notebook accordingly.

---

## Variables

**`staff_fear_rate`** — Proportion of staff at each facility who answered "Yes" to `HaveYouFearedForSafety`. Aggregated from individual-level binary responses to the facility × collection period level during Project 2. Range: 0 to 1.

**`trust_mean`** — Average youth response to `TrustStaffAtTheFacility`, coded Yes = 3, Sometimes = 2, No = 1 at the individual level, then averaged to the facility × collection period level. Range: 1 to 3.

**`total_staff`** — Total staff headcount per facility, computed by summing 18 demographic staff columns (by race and gender) from the Administrative Form. Used as a contextual variable only.

**`youth_per_staff`** — Ratio of `BudgetedCapacity` divided by `total_staff`. Measures staffing adequacy rather than raw facility size.

**Unit of analysis:** Facility-wave (one row per facility per collection period). n = 162 after dropping one row with a missing `trust_mean`.

---

## Method

**Spearman Correlation** was selected over alternatives for the following reasons:

| Method | Reason Ruled Out |
|--------|-----------------|
| Pearson Correlation | Assumes normal distribution; `staff_fear_rate` is right-skewed (max = 0.89) |
| Linear Regression | Assumes continuous outcome; `trust_mean` is an ordinal average |
| Causal Regression | No binary outcome; this is a pattern-finding question, not a causal claim |
| **Spearman Correlation** | **Ranks facilities rather than using raw values; robust to skew and outliers** |

---

## Key Findings

### Main Result
```
Spearman rho = -0.4256
p-value      < 0.0001
n            = 162
```
Facilities with higher staff fear rates consistently show lower youth trust in staff. The relationship is moderate in strength and statistically significant.

### Sensitivity Checks
| Condition | rho | p-value | n |
|-----------|-----|---------|---|
| Full Sample | -0.4256 | < 0.0001 | 162 |
| Outlier Removed (fear < 0.85) | -0.4150 | < 0.0001 | 161 |
| April 2025 only | -0.4280 | 0.0001 | 83 |
| October 2025 only | -0.3920 | 0.0004 | 79 |

The finding is stable across all four conditions. Removing the single highest-fear facility changes rho by less than 0.01.

### Staffing Feedback Analysis
| Variable | vs. staff_fear_rate | vs. trust_mean |
|----------|---------------------|----------------|
| `total_staff` (raw count) | rho = +0.48** | rho = -0.38** |
| `BudgetedCapacity` (youth slots) | rho = +0.34** | rho = -0.43** |
| `youth_per_staff` (ratio) | rho = -0.16* | rho = -0.10 (ns) |

`** p < 0.0001  * p < 0.05  ns = not significant`

The staffing adequacy ratio (`youth_per_staff`) does not significantly predict youth trust and barely predicts fear. The pattern instead tracks with **facility scale** — how large a facility is — rather than whether it is understaffed.

---

## Limitations

- **Reverse causation:** Spearman correlation is symmetric. The arrow could run from youth distrust to staff fear rather than the reverse — the data cannot establish direction.
- **Source of fear ambiguity:** The fear question does not identify whether staff feared youth, coworkers, or environmental conditions. `staff_fear_rate` is being interpreted as a staff-youth climate measure, but the variable does not guarantee that reading.
- **Clustering:** The same facility appears across two collection periods. Spearman does not account for within-facility clustering, meaning p-values are likely smaller than they should be. This will be addressed in Project 4.
- **Facility size as a confound:** `total_staff` and `BudgetedCapacity` correlate with both main variables, suggesting that facility scale may be shaping both staff fear and youth trust independently of a direct climate-to-climate relationship.

---

## How to Run

1. Open `project3_complete_analysis.ipynb` in Google Colab
2. Mount your Google Drive
3. Update `DATA_DIR` in Cell 2 to point to your folder containing the CIYJ Excel files and `merged_dataset.csv`
4. Run all cells in order

**Dependencies:** `pandas`, `numpy`, `scipy`, `openpyxl` — all installed automatically in Cell 1.

---

## File Structure

```
project3_complete_analysis.ipynb   # Main analysis notebook (this file)
spearman_results_summary.txt       # Plain-text output of all key numbers
```

---

## AI Verification

This analysis includes a structured AI pushback exercise (Cells 23–24) in which a complete prompt — including variable definitions, output, and preliminary interpretation — was submitted to an AI model for critique. One agreement and one discrepancy were documented. The discrepancy (reverse causation as an unnamed limitation) was incorporated into the final interpretation.

---

*PwC AI-Powered Nonprofit Consulting & Data Analytics Externship — Project 3*
*Pooja Patil · patilpoojap16@gmail.com · Columbia University Mailman School of Public Health*
