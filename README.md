# XGBoost-ES for Student Dropout Prediction

## Project Title

**An Engineered XGBoost-ES Model for Efficient Student Dropout Prediction in Resource-Constrained Higher Education Environments: A Hybrid Public-and-KNUST Dataset Approach**

## Overview

This repository contains the source code, experiment structure, and reproducibility materials for a machine learning research project on student dropout prediction in higher education. The project proposes **XGBoost-ES**, an engineered version of XGBoost that applies **early stopping and estimator truncation** to improve computational efficiency while preserving predictive performance in resource-constrained institutional settings.

The study focuses on structured student data and evaluates the proposed model against baseline classifiers using predictive and efficiency-oriented metrics.

## Research Objective

The main objective of this project is to develop and evaluate an **XGBoost-ES** model for student dropout prediction and compare it with baseline models under a reproducible experimental pipeline.

## Baseline Models

The following baseline models are used for comparison:

* Vanilla XGBoost
* Random Forest
* Logistic Regression
* LightGBM

## Proposed Model

### XGBoost-ES

The proposed model extends standard XGBoost by introducing **early-stopping-based estimator truncation**. Instead of always training through the full upper limit of boosting rounds, the model monitors validation performance and stops training when improvement plateaus. The best iteration is retained as the final effective estimator count.

## Reproducibility Settings

The planned core experimental configuration is:

* Random seed: **42**
* Learning rate: **0.1**
* Max depth: **6**
* Early stopping patience: **10**
* Cross-validation: **5-fold stratified CV**
* Class imbalance handling:

  * **SMOTE** on training folds only
  * **scale_pos_weight** for XGBoost-ES
* Evaluation metrics:

  * AUC-ROC
  * AUC-PR
  * F1-Macro
  * Precision
  * Recall
* Efficiency metrics:

  * Training time
  * Effective estimator count

## Planned Repository Structure

```text id="1feu6q"
Student-Dropout-XGBoost-ES/
│
├── README.md
├── requirements.txt
├── LICENSE
├── .gitignore
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_preprocessing.ipynb
│   ├── 02_baseline_models.ipynb
│   └── 03_xgboost_es_experiments.ipynb
│
├── src/
│   ├── data_preprocessing.py
│   ├── train_baselines.py
│   ├── train_xgboost_es.py
│   ├── evaluation.py
│   └── utils.py
│
└── results/
    ├── tables/
    └── figures/
```

## Dataset Plan

This project uses a **hybrid dataset strategy**:

1. **Public benchmark dataset**
   The UCI / Zenodo “Predict Students’ Dropout and Academic Success” dataset.

2. **Local KNUST/Ghana dataset**
   A de-identified institutional dataset for local contextual validation, subject to ethical approval and data-access permissions.

## Software Environment

The planned software stack includes:

* Python 3.10
* pandas 2.0
* numpy 1.24
* scikit-learn 1.2
* xgboost 2.0
* lightgbm 4.0
* imbalanced-learn
* scipy
* matplotlib
* jupyter

## Citation / Archiving

This repository is intended to be archived on Zenodo so that the codebase can be cited with a persistent DOI in the final dissertation submission.

## Author

**[Agboda Seraphim Senam]**
Kwame Nkrumah University of Science and Technology (KNUST)

## License

This project is released under the **MIT License**.



