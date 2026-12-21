# Corporate Bankruptcy Prediction Using Machine Learning

## Project Overview

This project predicts corporate bankruptcy using
financial indicators from Polish companies.

## Dataset

- Source: UCI Machine Learning Repository
- Dataset: Polish Companies Bankruptcy
- Selected file: 4year.arff
- Prediction horizon: Two years ahead
- Original observations: 9792
- Observations after duplicate removal: 9710
- Original financial predictors: 64
- Final predictors: 66, including two missingness indicators

## Methodology

- Exploratory data analysis
- Duplicate investigation and removal
- Stratified 80/20 train-test splitting
- Statistical missingness analysis
- Median imputation
- Robust scaling for Logistic Regression
- Machine learning model comparison
- Stratified five-fold cross-validation
- Randomized hyperparameter optimization
- Classification threshold optimization
- Permutation feature importance
- Prediction error and sensitivity analysis

## Models Compared

1. Dummy Baseline
2. Logistic Regression
3. Random Forest
4. Histogram Gradient Boosting

## Final Model

Optimized Histogram Gradient Boosting

## Final Testing Performance

| Metric | Value |
|---|---:|
| Accuracy | 97.48% |
| Precision | 81.40% |
| Recall | 67.96% |
| F1-score | 0.7407 |
| ROC-AUC | 0.9652 |
| PR-AUC (Average Precision) | 0.7909 |

## Reproduction

Download the original UCI dataset and select 4year.arff.
Run the project notebook in Google Colab.

The saved model expects predictors in the exact order
specified in Final_Model_Metadata.json, including the
two missingness indicators created before imputation.

Use the saved classification threshold rather than
the default threshold of 0.50.

## Limitations

The dataset is historically and geographically specific.
The classes are highly imbalanced.
External and temporal validation are recommended before
real-world application.

## Course

MIS444 - Predictive Analytics