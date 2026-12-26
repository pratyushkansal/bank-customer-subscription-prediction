# Bank Customer Subscription Prediction

A beginner-friendly machine learning classification project that predicts whether a bank customer will subscribe to a term deposit.

## Project Objective

The objective is to classify bank customers into two categories:

- `yes`: the customer subscribed to the term deposit
- `no`: the customer did not subscribe

## Dataset

This project uses the UCI Bank Marketing Dataset.

- Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/222/bank+marketing)
- Dataset file: `bank-full.csv`
- Target column: `y`

## Models Used

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

## Workflow

1. Load the dataset
2. Inspect data types, missing values, duplicates, and unknown values
3. Remove exact duplicate rows
4. Encode the target and categorical features
5. Split the data into training and testing sets
6. Train three classification models
7. Compare the models using classification metrics
8. Analyse confusion matrices
9. Select the best model using the verified F1-score

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Project Files

```text
Bank_Customer_Subscription_Prediction/
│
├── data/
│   ├── bank-full.csv
│   ├── bank.csv
│   └── bank-names.txt
│
├── bank_subscription_prediction_dataset_setup.ipynb
├── project_report.md
└── README.md
```

## Libraries

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn

## Important Note

The final accuracy, precision, recall, and F1-score values must be copied from the executed notebook. They should not be estimated or manually invented.

## Project Category

Machine Learning — Classification

