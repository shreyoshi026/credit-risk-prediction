# Credit Risk Prediction & Risk Segmentation

## Project Overview

This project develops a machine-learning pipeline for predicting loan application default risk and segmenting applicants into interpretable risk groups.

The project uses a large loan-application dataset containing **121,856 training applications and 40 original variables**. The workflow covers data quality assessment, feature engineering, missing-value handling, model development, threshold optimization, and risk segmentation.

The objective is to build a reproducible credit-risk screening workflow while evaluating model performance using metrics appropriate for an imbalanced classification problem.

---

## Objectives

- Assess and clean borrower and loan-application data.
- Engineer financially interpretable features.
- Develop and compare multiple classification models.
- Evaluate performance using precision, recall, F1, ROC-AUC and PR-AUC.
- Optimize the classification threshold using validation-set F1.
- Create probability-based risk segments.
- Identify influential predictors using Random Forest feature importance.

---

## Dataset

The training dataset contains:

- **121,856 loan applications**
- **40 original variables**
- Binary target variable: `Default`
- Default = 0: **112,011 applications (91.92%)**
- Default = 1: **9,845 applications (8.08%)**

The dataset contains borrower demographics, income, loan characteristics, employment information, credit-related variables, application information and categorical borrower attributes.

The raw dataset is not included in the GitHub repository. It should be obtained separately and placed in:

```text
data/raw/
