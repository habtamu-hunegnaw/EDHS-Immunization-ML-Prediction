# Explainable ML Prediction of Incomplete Basic Childhood Immunization in Ethiopia

This repository contains code and reproducibility materials for the study **"Explainable Machine Learning Prediction of Incomplete Childhood Immunization in Ethiopia: A Temporal Validation Study."**

## Study overview

The analysis uses four Ethiopia Demographic and Health Surveys (EDHS: 2005, 2011, 2016, and 2024/25) to study incomplete basic immunization among children aged 12–23 months.

The primary outcome is incomplete basic immunization, defined as missing at least one of the following antigens: BCG, the third DPT-containing dose, the third polio dose, or the first measles dose.

The temporal validation design uses 2005–2016 data for model development and the 2024/25 survey as the independent temporal test set.

## Repository contents

- `notebooks/01_pooled_preprocessing.ipynb`: survey-specific extraction, harmonization, outcome construction, and preparation of the pooled analytical dataset.
- `results/`: place for non-disclosive aggregate tables, figures, and model-performance summaries as they are added.
- `src/`: reusable analysis scripts (planned).
- `docs/`: data-access and variable documentation (planned).

## Data access and restrictions

The original EDHS microdata are **not included** in this repository. Researchers must request access directly from the [DHS Program](https://dhsprogram.com/data/). Access is subject to DHS Program approval and data-use conditions.

Do not upload or redistribute original DHS `.SAV` files, row-level child records, or derived microdata unless the applicable data-use permission explicitly allows it. Only code, documentation, and disclosure-safe aggregate outputs should be shared publicly.

The preprocessing notebook expects the four survey files to be available in the user's own Google Drive. Update the file paths in the notebook to match your approved local copies.

## Reproducibility

The notebook is designed for Google Colab or a Python Jupyter environment. Install the packages listed in `requirements.txt` and ensure that the approved DHS survey files are available at the paths configured in the notebook.

## Citation

If you use this repository, please cite the associated manuscript once its publication details are available. Until then, cite the repository URL and access date.

## Disclaimer

The code and reported results are research materials. Model predictions and SHAP feature attributions should not be interpreted as causal effects or as a validated clinical/public-health decision rule.
