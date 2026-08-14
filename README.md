# QSAR Generalization Failure in Natural Product Chemical Space

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10](https://img.shields.io/badge/python-3.10-blue.svg)](https://www.python.org/downloads/release/python-3100/)
[![RDKit](https://img.shields.io/badge/RDKit-2025.09-green.svg)](https://www.rdkit.org/)

## Overview

This repository contains the complete computational pipeline for:

> **Structural and Activity Distribution Shifts Contribute Distinctly to QSAR Generalization Failure in Natural Product Chemical Space: A Systematic Benchmarking Study**
>
> Abubakar Siddiq Salihu, Wan Mohd Nuzul Hakimi Wan Salleh

### Key Findings

Across six machine-learning architectures and three protein targets, mean MCC decreased from 0.549 under random-split evaluation to 0.226 under NP holdout evaluation, corresponding to an approximately 58.8% relative decline. The original four-model benchmark in Notebook 02 showed a 62% decline (mean MCC 0.559 to 0.210); the expanded six-model analysis in Notebook 04 confirmed that the overall generalisation pattern was not specific to the original model set.

Two forms of dataset shift were examined:

1. **Structural domain shift:** NP compounds occupy chemical space less similar to the synthetic ChEMBL training domain. Maximum Morgan Tanimoto similarity was consistently associated with prediction confidence, supporting structural distance as an important component of NP generalisation difficulty.

2. **Activity-distribution shift:** COCONUT-confirmed compounds showed substantially lower proportions above the predefined pChEMBL 6 activity threshold than corresponding synthetic training sets. Tanimoto-stratified comparator analyses evaluated both groups against the same 80% synthetic structural reference set. In the high-similarity interval, 5-LOX retained a lower COCONUT active rate (40.0% vs 63.6%; OR = 0.38; unadjusted Fisher p = 0.017), whereas AChE was directionally similar but non-significant (p = 0.060) and COX-2 converged (p = 1.000). These bin-wise tests are exploratory and support a target-dependent partial-separability interpretation rather than universal independence.

Four applicability-domain metrics were additionally evaluated. Their relationship with prediction correctness was strong for AChE but weak or absent for 5-LOX, a pattern consistent with structural and model-based AD metrics providing incomplete warning when non-structural distribution shift contributes substantially to prediction failure.

Overall, NP holdout benchmarking reflects multiple interacting forms of dataset shift. Structural similarity, activity-label distribution, prediction confidence, and NP subgroup composition should therefore be characterised separately when interpreting QSAR performance in natural-product chemical space.

---

## Repository Structure

```
np-qsar-np-domain-shift/
├── README.md
├── LICENSE
├── requirements.txt
├── Notebook/
│   ├── 01_data_curation.ipynb          # ChEMBL + COCONUT curation pipeline
│   ├── 02_modeling_pipeline.ipynb      # Core modeling and analysis pipeline
│   ├── 03_mechanism_decomposition.ipynb # Mechanism decomposition analyses
│   └── 04_model_breadth_and_ad.ipynb   # Model breadth and AD comparison
├── data/
│   ├── data_README.md                  # Data sources and reproduction instructions
│   ├── curation_log.txt                # All curation decisions documented
│   ├── dataset_summary.csv             # Compound counts per target and group
│   └── deduplication_report.csv        # Cross-set deduplication statistics
└── Results/
    ├── figures/                        # All manuscript and supplementary figures
    ├── Tables and Models/              # Result tables and CSV outputs
    └── results_README.md               # Expected outputs per notebook
```

---

## Targets

| Target | ChEMBL ID | Protein Family | Synthetic n | NP n |
|---|---|---|---|---|
| Acetylcholinesterase (AChE) | CHEMBL220 | Serine hydrolase | 4,248 | 412 |
| 5-Lipoxygenase (5-LOX) | CHEMBL215 | Iron dioxygenase | 1,724 | 401 |
| Cyclooxygenase-2 (COX-2) | CHEMBL230 | Fatty acid cyclooxygenase | 3,513 | 171 |

---

## Models

| Model | Library | Key Settings |
|---|---|---|
| Random Forest | scikit-learn | 200 trees, balanced class weights |
| XGBoost | xgboost | 200 estimators, lr=0.05 |
| SVM | scikit-learn | RBF kernel, C=1.0, balanced |
| Feedforward NN | PyTorch | 512-256-128, batch norm, dropout, early stopping |
| Gradient Boosting | scikit-learn | 200 estimators, lr=0.05, subsample=0.8, max_depth=4 |
| SGD Logistic | scikit-learn | log_loss, class_weight=balanced |

---

## Requirements

### Data requirements (download separately)

- **ChEMBL 36 SQLite** (~23 GB extracted): https://ftp.ebi.ac.uk/pub/databases/chembl/ChEMBLdb/releases/chembl_36/
- **COCONUT 2.0 lite CSV** (~191 MB): https://coconut.naturalproducts.net/download (select `coconut_csv_lite` — May 2026 release)

Notebooks 03 and 04 require only the curated CSV outputs from Notebook 01 (~15 MB total); the large source files are not needed.

### Python packages

```bash
pip install -r requirements.txt
```

Core dependencies for Notebooks 03 and 04: `scipy` (Fisher's exact test, Spearman correlation) and `scikit-learn >= 1.3` (GradientBoostingClassifier, SGDClassifier, leverage computation). All are included in `requirements.txt`. See `requirements.txt` for minimum compatible package versions (not exact environment pins).

---

## How to Run

### Step 1: Data curation (local machine, Jupyter)

Notebook 01 runs locally against your ChEMBL SQLite and COCONUT CSV files. Runtime: 15–30 minutes.

1. Clone this repository
2. Download ChEMBL 36 SQLite and COCONUT 2.0 lite CSV (links above)
3. Open `Notebook/01_data_curation.ipynb` in Jupyter
4. Edit the file paths in `CONFIG` (Cell 01): `chembl_db`, `coconut_csv`, `output_dir`
5. Run all cells
6. Upload the output directory to Google Drive: `My Drive/np_qsar_project/data/`

### Step 2: Core modeling pipeline (Google Colab, CPU runtime)

Notebook 02 trains the four primary models (Random Forest, XGBoost, SVM, and FFNN) under three split strategies, runs SHAP analysis, physicochemical comparisons, and UMAP projections. Runtime: approximately 2–4 hours.

1. Upload `Notebook/02_modeling_pipeline.ipynb` to Google Colab
2. Set `CONFIG['data_dir']` and `CONFIG['output_dir']` in Cell 01 to match your Drive paths
3. Runtime → Change runtime type → CPU
4. Run all cells

### Step 3: Mechanism decomposition (Google Colab, CPU runtime)

Notebook 03 implements a Tanimoto-stratified synthetic comparator analysis (both NP and synthetic holdout compounds evaluated against the same 80% reference set), NP-score threshold sensitivity at 0.3/0.5/0.7, and a baseline generalisation comparison. Results are reported in Table S3, Table S4, Fig. S3, and Fig. S4. Runtime: ~20–30 minutes.

1. Upload `Notebook/03_mechanism_decomposition.ipynb` to Google Colab
2. Set `CONFIG['data_dir']` and `CONFIG['results_dir']` in Cell 01
3. Run all cells
4. Copy S-numbered outputs from `results/reviewer_analyses/figures/` to `Results/figures/` and from `results/reviewer_analyses/` to `Results/Tables and Models/`

### Step 4: Model breadth and AD comparison (Google Colab, CPU runtime)

Notebook 04 trains GradientBoosting and SGD classifiers and compares four applicability domain metrics. Runtime: ~25–40 minutes (GBM training is the bottleneck).

1. Upload `Notebook/04_model_breadth_and_ad.ipynb` to Google Colab
2. Set `CONFIG['data_dir']` and `CONFIG['results_dir']` in Cell 01
3. Run all cells
4. Copy S-numbered outputs to `Results/figures/` and `Results/Tables and Models/`

---

## Expected Outputs

### Notebooks 01–02

**Figures (→ `Results/figures/`):** Figure1_UMAP_chemical_space.png, Figure2_Tanimoto_distributions.png, Figure3_performance_heatmap.png, Figure4_domain_shift_correlation.png, Figure5_SHAP_comparison.png, FigureS1_pChEMBL_distributions.png, FigureS2_Tanimoto_by_criterion.png

**Tables/CSV outputs (→ `Results/Tables and Models/`):** Table1_full_results.csv, Table2_mcc_summary_pivot.csv, Table3_correlation_results.csv, model_results.csv, correlation_summary.csv. Notebook 02 also writes a runtime-specific `reproducibility_report.txt` when executed; this environment log is not committed because it depends on the execution environment.

### Notebook 03 (→ `Results/figures/` and `Results/Tables and Models/`)

**Figures:** FigS3_threshold_sensitivity.png, FigS4_matched_tanimoto.png

**Tables:** TableS3_threshold_sensitivity_full.csv, TableS3_active_rate_by_threshold.csv, TableS4_fisher_matched_tanimoto.csv, TableS4_bin_active_rates.csv, TableS4_baseline_generalization.csv

### Notebook 04 (→ `Results/figures/` and `Results/Tables and Models/`)

**Figures:** FigS5_ad_metric_comparison.png, FigS6_model_comparison.png

**Tables:** Table2_updated_with_new_models.csv, TableS5_ad_metric_correlations.csv, TableS5_per_compound_ad_metrics.csv, TableS6_maccs_tanimoto_sensitivity.csv

---

## Reproducibility

All random seeds are fixed at 42. Multi-seed stability confirmed for Random Forest across five seeds (42, 7, 13, 99, 2024); MCC standard deviations ≤ 0.038 across all targets. Full environment details are saved to `reproducibility_report.txt` by Notebook 02.

---

## Citation

If you use this code or data, please cite:

```bibtex
@article{salihu2026qsar,
  title   = {Structural and Activity Distribution Shifts Contribute Distinctly
             to {QSAR} Generalization Failure in Natural Product Chemical Space:
             A Systematic Benchmarking Study},
  author  = {Salihu, Abubakar Siddiq and {Wan Salleh}, Wan Mohd Nuzul Hakimi},
  journal = {Journal of Computer-Aided Molecular Design},
  year    = {2026},
}
```

For the multi-algorithm QSAR benchmarking methodology, see also:

> Das S, Ojha PK (2026) Predictive q-RASAR modeling of intrinsic toxicity of pharmaceuticals and bioactive compounds in cats. *J Hazard Mater* 504:141274. https://doi.org/10.1016/j.jhazmat.2026.141274

---

## Corresponding Authors

**Abubakar Siddiq Salihu**
- Department of Pure and Industrial Chemistry, Umaru Musa Yar'adua University, Katsina, Nigeria
- ORCID: [0000-0002-4425-7524](https://orcid.org/0000-0002-4425-7524)
- Email: abusiddiq.salihu@umyu.edu.ng

---

## License

Code released under the [MIT License](LICENSE).

Data sources: ChEMBL 36 (CC BY-SA 3.0) and COCONUT 2.0 (CC0).
