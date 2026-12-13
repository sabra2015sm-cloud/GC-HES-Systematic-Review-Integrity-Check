Supplementary Descriptive Integrity-Check R Script
==================================================

Manuscript
----------
Multi-Objective Optimisation of Grid-Connected Hybrid Energy Systems:
A Systematic Review and Evidence Synthesis of Cost, Reliability, and Smart-Grid Integration

Synchronized submission files
-----------------------------
Workbook: Next_Energy_Supplementary_Dataset_SUBMISSION_READY_FINAL.xlsx
R script: Supplementary_Descriptive_Integrity_Check_SUBMISSION_READY.R
Synchronization date: 19 September 2026

Purpose
-------
The script reproduces the descriptive and audit-oriented results reported in the revised manuscript. It verifies the revision-stage evidence denominator and the study-level descriptive coding used in the structured evidence synthesis.

Expected checks
---------------
- 73 legacy bibliography-linked records audited
- 17 retained primary studies
- 56 revision-stage exclusions
- Exclusion categories: 26 + 2 + 3 + 7 + 12 + 6 = 56
- 9 direct within-study algorithm-comparison studies
- Evidence profile: PV 17; wind 15; explicit storage 12; economic/import-loss 16; reliability/grid-performance 16; environmental/renewable-fraction 9; direct algorithm comparison 9
- Six-domain study-level reporting/reproducibility appraisal summaries for all 17 retained studies
- 12 Reviewer-2 contextual/adjacent literature records

The script intentionally does NOT calculate
-------------------------------------------
- Hedges' g or any pooled effect size
- tau-squared, I-squared or Cochran's Q
- funnel plots, Egger tests or trim-and-fill
- meta-regression
- TOST or pooled algorithm-equivalence statistics

Reason
------
A harmonised, source-verifiable set of arm-level means, dispersion measures and statistical sample sizes is not reproducibly available across the retained studies. The revised manuscript therefore uses structured study-level evidence synthesis rather than pooled meta-analysis. Optimisation scenarios, Pareto solutions, design alternatives and algorithm iterations are not treated as independent statistical sample sizes.

Required R packages
-------------------
readxl, dplyr, tidyr, stringr, ggplot2, readr

The script does not install packages automatically. Install missing packages before execution to preserve a transparent computing environment.

Example command
---------------
Rscript Supplementary_Descriptive_Integrity_Check_SUBMISSION_READY.R Next_Energy_Supplementary_Dataset_SUBMISSION_READY_FINAL.xlsx descriptive_integrity_outputs

Expected outputs
----------------
00_integrity_check_results.csv
01_eligibility_audit_copy.csv
02_exclusion_counts_recomputed.csv
03_verified_evidence_profile.csv
04_direct_algorithm_comparison_studies.csv
05_reporting_appraisal_summary.csv
06_source_verification_summary.csv
07_consistency_register_copy.csv
Figure_Descriptive_Evidence_Profile.png
sessionInfo.txt

Interpretation
--------------
A PASS result means that the synchronized workbook reproduces the manuscript-level descriptive counts expected by the script. It is a descriptive integrity check and does not constitute a pooled statistical meta-analysis.
