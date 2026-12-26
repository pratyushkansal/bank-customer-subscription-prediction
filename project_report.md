# Bank Customer Subscription Prediction

## 1. Introduction

Banks contact customers through marketing campaigns to promote term-deposit products. The purpose of this project is to use customer and campaign information to classify whether a customer is likely to subscribe to a term deposit.

## 2. Problem Statement

Build a classification model that predicts whether a bank customer will subscribe to a term deposit. The prediction target is the `y` column, where `yes` means that the customer subscribed and `no` means that the customer did not subscribe.

## 3. Dataset Description

The project uses the UCI Bank Marketing Dataset.

- Source: [UCI Bank Marketing Dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing)
- File used: `bank-full.csv`
- Target column: `y`
- Target classes: `yes` and `no`
- Feature types: numerical and categorical customer/campaign attributes

The notebook loads the dataset using a semicolon separator because that is the format used by the source file.

## 4. Data Preprocessing

The following preprocessing steps were included in the notebook:

1. Loaded the dataset into a pandas DataFrame.
2. Inspected data types and missing values.
3. Checked for duplicate rows.
4. Removed exact duplicate rows after checking their count.
5. Inspected `unknown` values and kept them as an explicit category instead of treating them as missing values.
6. Converted the target column from `yes`/`no` into `1`/`0` for model training.
7. Converted categorical input columns into dummy variables.
8. Split the data into training and testing sets using an 80:20 ratio and stratification.
9. Standardised features for Logistic Regression. Decision Tree and Random Forest used the encoded, unscaled features.

## 5. Exploratory Data Analysis

The notebook includes the following visualisations and inspections:

- Target-class distribution
- Customer age distribution
- Subscription rate by job category
- Descriptive statistics for selected numerical features
- Missing-value and duplicate-row checks

These analyses help understand the dataset before model training and identify whether the target classes are balanced.

## 6. Models Implemented

Three classification algorithms were implemented:

### Logistic Regression

Logistic Regression estimates the probability that a customer belongs to the subscription class. It is a simple and explainable baseline classification algorithm.

### Decision Tree Classifier

A Decision Tree classifies customers by making a sequence of feature-based decisions. Its decision process is relatively easy to explain.

### Random Forest Classifier

Random Forest combines multiple decision trees and uses their combined predictions to produce the final class prediction.

## 7. Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

F1-score is especially useful when the target classes are not equally represented because it combines precision and recall into one measure.

## 8. Model Comparison and Results

The notebook calculates the metrics on the same test set and creates a comparison table named `comparison_df`.

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | To be populated from executed notebook | To be populated from executed notebook | To be populated from executed notebook | To be populated from executed notebook |
| Decision Tree | To be populated from executed notebook | To be populated from executed notebook | To be populated from executed notebook | To be populated from executed notebook |
| Random Forest | To be populated from executed notebook | To be populated from executed notebook | To be populated from executed notebook | To be populated from executed notebook |

The notebook automatically identifies the best model using the highest F1-score. Numerical results must be copied from the executed notebook and should not be estimated manually.

## 9. Results Interpretation

After execution, the model with the highest F1-score should be selected as the strongest model for this experiment. The confusion matrices should also be examined to understand false positives and false negatives.

If the target classes are imbalanced, accuracy alone should not determine the final model choice. Recall and F1-score should also be considered.

## 10. Limitations

- Results depend on the selected train-test split.
- The models are evaluated on historical data and may not generalise perfectly to future campaigns.
- The model predicts customer behaviour; it does not guarantee that a customer will subscribe.
- Further business validation is required before using predictions in a real marketing campaign.

## 11. Conclusion

This project demonstrates how classification algorithms can be used to predict bank customer subscription behaviour. Logistic Regression, Decision Tree, and Random Forest were implemented and compared using standard classification metrics. The final model selection should be based on the verified test-set results produced by the notebook, with particular attention to F1-score, recall, and the confusion matrix.

