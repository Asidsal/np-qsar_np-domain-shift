# Data

This directory contains the curated target-specific datasets used in the study, together with curation metadata and summary statistics. Nine curated CSV files are included: synthetic training, NP test, and combined datasets for AChE, 5-LOX, and COX-2.

The original ChEMBL 36 and COCONUT 2.0 source databases are not redistributed here. The curated datasets can be reproduced by running `Notebook/01_data_curation.ipynb` against those source databases.

---

## Included files

| File | Description |
|---|---|
| `AChE_synthetic_train.csv` | Synthetic training compounds for AChE (CHEMBL220) |
| `AChE_np_test.csv` | NP test compounds for AChE |
| `AChE_combined.csv` | Combined (train + test) for AChE |
| `5LOX_synthetic_train.csv` | Synthetic training compounds for 5-LOX (CHEMBL215) |
| `5LOX_np_test.csv` | NP test compounds for 5-LOX |
| `5LOX_combined.csv` | Combined for 5-LOX |
| `COX2_synthetic_train.csv` | Synthetic training compounds for COX-2 (CHEMBL230) |
| `COX2_np_test.csv` | NP test compounds for COX-2 |
| `COX2_combined.csv` | Combined for COX-2 |
| `dataset_summary.csv` | Compound counts per target and group |
| `deduplication_report.csv` | Cross-set deduplication statistics |
| `curation_log.txt` | All curation decisions, step by step |

---

## Curation protocol

### Source databases

- **ChEMBL 36** (SQLite local instance): bioactivity data extracted with IC50/Ki measurement types, pChEMBL ≥ 5.0, single-protein target restriction, assay confidence score ≥ 8
- **COCONUT 2.0** (May 2026 release): NP membership lookup by InChIKey

### Standardisation

SMILES standardised with RDKit 2025.09: largest fragment retained, charges neutralised, explicit hydrogens removed. Compounds with fewer than 7 heavy atoms excluded. Duplicates resolved by InChIKey, retaining median pChEMBL.

### Activity threshold

All retained bioactivity records satisfy pChEMBL ≥ 5.0. Within this curated range, compounds with pChEMBL ≥ 6.0 (IC50/Ki ≤ 1 μM) were coded as **active**, whereas compounds with 5.0 ≤ pChEMBL < 6.0 were coded as **below-threshold/inactive** for the binary classification task.

### NP classification

A compound was classified as a natural product if it satisfied either:

1. Its InChIKey appeared in COCONUT 2.0 (**COCONUT-confirmed**)
2. Its Ertl NP-likeness score (implemented in RDKit) met the operational threshold of ≥ 0.5 but it did not appear in COCONUT (**NP-score-only**)

Because the NP-likeness score is continuous and has no universal binary cutoff, sensitivity analyses were additionally performed at thresholds of 0.3 and 0.7 (Notebook 03).

### Dataset composition

| Target | Synthetic train | COCONUT-confirmed | NP-score-only | Total NP |
|---|---:|---:|---:|---:|
| AChE | 4,248 | 214 | 198 | 412 |
| 5-LOX | 1,724 | 119 | 282 | 401 |
| COX-2 | 3,513 | 115 | 56 | 171 |

The totals above represent target–compound records within each target-specific dataset. They should not be interpreted as a count of globally unique molecular structures, because the same compound may have reported activity against more than one target.

Cross-set deduplication removed 10 compounds on the basis of tautomeric connectivity-layer InChIKey matching.

### Column reference

| Column | Description |
|---|---|
| `std_smiles` | Standardised canonical SMILES |
| `inchikey` | Standard InChIKey |
| `pchembl_value` | Median pChEMBL value |
| `activity` | Binary activity label (1 = active, 0 = inactive) |
| `scaffold` | Bemis-Murcko scaffold SMILES |
| `np_likeness_score` | Ertl NP-likeness score |
| `coconut_confirmed` | True/False membership in COCONUT 2.0 |
| `np_group` | NP classification group |
| `target` | ChEMBL target identifier |

---

## Reproduction

To reproduce the curated datasets from source:

1. Download ChEMBL 36 SQLite: https://ftp.ebi.ac.uk/pub/databases/chembl/ChEMBLdb/releases/chembl_36/
2. Download COCONUT 2.0 lite CSV: https://coconut.naturalproducts.net/download
3. Run `Notebook/01_data_curation.ipynb` with paths set in `CONFIG`
