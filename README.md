# finalspring26

# Telco Customer Churn

NYU Data Bootcamp final project. Spring 2026. Ishaan Banerjee.

## Overview

This project builds a classifier to predict whether a telecom customer will churn (cancel their service) in the next billing cycle. I use the IBM Telco Customer Churn dataset (7,043 customers, 21 features) and compare three models from the course: logistic regression, KNN, and a random forest.

## Files

- **`EDA01.ipynb`** — Loading, cleaning, and exploratory data analysis. Covers what drives churn across customer segments (tenure, contract type, internet service, payment method, service add-ons).
- **`MODELING02.ipynb`** — Train/test split, dummy encoding, baseline, three models with grid search, model comparison, feature interpretation, threshold tuning, and discussion.

## Main result

Random forest performed best with a test ROC-AUC of 0.84, with logistic regression close behind (0.84) and KNN slightly lower (0.82). All three meaningfully beat the "predict no churn" baseline. After tuning the decision threshold down from 0.5 to 0.35, the final model catches about 86% of churners on the test set.

The strongest predictors of churn are tenure (new customers churn fast), contract type (month-to-month customers churn ~3x more than long-contract customers), internet service type (fiber optic churns more than DSL), and payment method (electronic check churns more than automatic methods).

## Data

IBM Telco Customer Churn dataset, hosted on GitHub: https://github.com/IBM/telco-customer-churn-on-icp4d

## How to run

Both notebooks are self-contained and can be opened in Google Colab. The dataset loads directly from GitHub, so no local download is needed. Open `EDA01.ipynb` first, then `MODELING02.ipynb`.
