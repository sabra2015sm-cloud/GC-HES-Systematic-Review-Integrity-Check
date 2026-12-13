# GC-HES-Systematic-Review-Integrity-Check
Reproducible R script and supplementary dataset for descriptive integrity checks on multi-objective optimization of grid-connected hybrid energy systems (Next Energy, 2027).
# Supplementary Descriptive Integrity-Check R Script

## Associated Publication
**Title:** Multi-Objective Optimisation of Grid-Connected Hybrid Energy Systems: A Systematic Review and Evidence Synthesis of Cost, Reliability, and Smart-Grid Integration  
**Authors:** Sabra M. Khaleel, Rana H. A. Zubo, Raed Abd-Alhameed  
**Journal:** *Next Energy* (Elsevier), Vol. 14, Article 101135 (2027)  
**DOI:** [10.1016/j.nxener.2026.101135](https://doi.org/10.1016/j.nxener.2026.101135)

---

## Synchronized Submission Files
* **Workbook:** `Next_Energy_Supplementary_Dataset_SUBMISSION_READY_FINAL.xlsx`
* **R Script:** `Supplementary_Descriptive_Integrity_Check_SUBMISSION_READY.R`
* **Synchronization Date:** 19 September 2026

## Purpose
This script reproduces the descriptive and audit-oriented results reported in the published manuscript. It verifies the revision-stage evidence denominator and the study-level descriptive coding used in the structured evidence synthesis.

## Expected Integrity Checks
* **73** legacy bibliography-linked records audited
* **17** retained primary studies
* **56** revision-stage exclusions (`26 + 2 + 3 + 7 + 12 + 6 = 56`)
* **9** direct within-study algorithm-comparison studies
* **Evidence Profile:** PV (17); Wind (15); Explicit storage (12); Economic/import-loss (16); Reliability/grid-performance (16); Environmental/renewable-fraction (9); Direct algorithm comparison (9)
* **Six-domain** study-level reporting/reproducibility appraisal summaries for all 17 retained studies
* **12** contextual/adjacent literature records

## Scope & Methodological Note
The script intentionally does **NOT** calculate:
* Hedges' $g$ or any pooled effect size
* $\tau^2$, $I^2$, or Cochran's $Q$
* Funnel plots, Egger tests, or trim-and-fill
* Meta-regression, TOST, or pooled algorithm-equivalence statistics

*Reason:* A harmonised, source-verifiable set of arm-level means, dispersion measures, and statistical sample sizes is not reproducibly available across the retained studies. Optimisation scenarios, Pareto solutions, design alternatives, and algorithm iterations are not treated as independent statistical sample sizes.

## Requirements & Usage
### Required R Packages
`readxl`, `dplyr`, `tidyr`, `stringr`, `ggplot2`, `readr`

*(Install missing packages manually before execution to preserve a transparent computing environment.)*

### Example Command
```bash
Rscript Supplementary_Descriptive_Integrity_Check_SUBMISSION_READY.R Next_Energy_Supplementary_Dataset_SUBMISSION_READY_FINAL.xlsx descriptive_integrity_outputs
