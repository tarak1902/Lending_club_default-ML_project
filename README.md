
# Loan Default Prediction using Machine Learning

## Project Overview

This project predicts whether a borrower will fully repay a loan or default using the LendingClub Loan Dataset.

# process of doingg this project

- Data Cleaning
- Missing Value Handling
- Feature Engineering
- Target Leakage Detection
- Model Evaluation
- Hyperparameter Tuning
- Explainable AI (SHAP)

# Business Problem

Loan defaults can result in significant financial losses for lenders.

The objective of this project is to identify borrowers with a high probability of default before loan approval.

This allows financial institutions to:

- Reduce risk
- Improve loan approval decisions
- Optimize lending strategies

# Dataset

Dataset: LendingClub Loan Dataset downloaded from kaggle

50,000 loan records

# Major Challenges Faced During the Project

## Challenge 1: Excessive Missing Values

Many columns contained more than 95% missing values.

### Solution

Columns with extremely high missing percentages were removed.

This reduced noise and improved model quality.


## Challenge 2: Class Imbalance

The dataset contained significantly more Fully Paid loans than Charged Off loans.


### Why It Matters

A model can achieve high accuracy simply by predicting the majority class.

### Solution

Class balancing techniques and appropriate evaluation metrics such as Recall and ROC-AUC were used.


## Challenge 3: Target Leakage 

Initially, Logistic Regression achieved nearly perfect accuracy.

At first, this appeared to be an excellent result, but i identifed as leakage



### Leakage Features Identified

Examples:

- total_rec_prncp
- total_rec_int
- total_rec_late_fee
- total_pymnt
- total_pymnt_inv
- recoveries
- collection_recovery_fee
- last_pymnt_amnt


All leakage features were removed.

### Key Learning

A model with unrealistically high performance is often a warning sign rather than a success.


# Data Preprocessing

## Data Cleaning

Performed:

- Removal of irrelevant identifiers
- Removal of high-missing-value columns
- Filtering target classes
- Missing value treatment


## Missing Value Handling

### Numerical Features

Median Imputation

### Categorical Features

Filled with:

Unknown

# Models Implemented

## Logistic Regression

## Random Forest

## XGBoost

Selected as the final model due to strong performance on tabular data.

# Model Evaluation

Metrics Used:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- ROC-AUC


# Cross Validation

## Why Cross Validation?

A single train-test split can be misleading.

Performance may vary depending on how the data is split.

## Method

5-Fold Cross Validation

## Results

Mean ROC-AUC ≈ 0.70

Standard Deviation ≈ 0.008

### Interpretation

The low variance indicates stable model performance across multiple folds.

# Hyperparameter Tuning

## Method

RandomizedSearchCV

## Best Parameters

```python
{
    'subsample': 0.8,
    'n_estimators': 200,
    'max_depth': 3,
    'learning_rate': 0.05,
    'colsample_bytree': 0.8
}
```

### Insight

The optimized model preferred a shallower tree structure, suggesting that simpler models generalized better than deeper trees.


# Explainable AI (SHAP)

SHAP was used to explain both:

- Global Model Behavior
- Individual Predictions


## Global Insights

Most influential features:

1. Interest Rate (int_rate)
2. Loan Term
3. Debt-to-Income Ratio (DTI)
4. Loan Amount
5. Credit Utilization Features

### Key Finding

Interest Rate emerged as the strongest predictor of default risk.

This suggests that the lender's pricing mechanism already captures a large amount of borrower risk information.


## Local Insights

SHAP Waterfall Plots were used to explain individual borrower predictions.

This allowed identification of:

- Factors increasing default risk
- Factors reducing default risk

for a specific borrower.


# Results

## Final Model

XGBoost

### Performance

| Metric | Value |
|----------|----------|
| Accuracy | ~70% |
| ROC-AUC | ~0.71 |
| Cross Validation ROC-AUC | ~0.70 |


# What I Learned

This project helped me understand several practical machine learning concepts

### Technical Skills

- Data Cleaning (EDA)
- Missing Value Handling
- Feature Engineering
- One-Hot Encoding
- Logistic Regression
- Random Forest
- XGBoost
- Hyperparameter Tuning
- SHAP Explainability


# Conclusion

This project demonstrates a complete end-to-end machine learning workflow for credit risk prediction.

Beyond building predictive models, the project emphasized the importance of data quality, target leakage detection, model validation, and explainability.

The experience reinforced a key data science principle:

"Understanding why a model works is often more valuable than simply knowing that it works."
