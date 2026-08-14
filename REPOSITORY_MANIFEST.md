# Repository Manifest

This repository is the public reproducibility package for the current revised manuscript.

## Authoritative analysis files

- `Notebook/01_data_curation.ipynb` — ChEMBL 36 and COCONUT 2.0 curation for AChE, 5-LOX and COX-2.
- `Notebook/02_modeling_pipeline.ipynb` — four-model primary benchmark and main Figures 1–5 / Figures S1–S2.
- `Notebook/03_mechanism_decomposition.ipynb` — corrected common-reference Tanimoto-stratified comparator analysis and NP-score threshold sensitivity.
- `Notebook/04_model_breadth_and_ad.ipynb` — GBM/SGD model-breadth analysis, applicability-domain comparison and MACCS sensitivity.

## Corrected reviewer-analysis outputs

- Table S3: `TableS3_threshold_sensitivity_full.csv`, `TableS3_active_rate_by_threshold.csv`, `TableS3_N_by_threshold.csv`.
- Table S4: `TableS4_fisher_matched_tanimoto.csv`, `TableS4_bin_active_rates.csv`, `TableS4_baseline_generalization.csv`.
- Table S5: `TableS5_ad_metric_correlations.csv`, `TableS5_per_compound_ad_metrics.csv`.
- Table S6: `TableS6_maccs_tanimoto_sensitivity.csv`.
- Reviewer figures: `FigS3_threshold_sensitivity.png` through `FigS6_model_comparison.png`.

The corrected Table S4 evaluates both COCONUT-confirmed NP compounds and the synthetic holdout against the same 80% synthetic structural reference set. The 5-LOX [0.55, 1.00] comparison is 40.0% versus 63.6% active, OR = 0.381, two-sided Fisher p = 0.0172 (unadjusted; exploratory).
