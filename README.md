# Customer Churn Prediction

A Machine Learning project for predicting whether a telecom customer is likely to churn.

## Project Overview

Customer churn prediction helps a company identify customers who may leave its service.

In this project, a telecom customer dataset is analyzed and used to build a Logistic Regression classification model.

The project covers:

* Data cleaning
* Exploratory Data Analysis
* Data preprocessing
* Categorical encoding
* Feature scaling
* Feature engineering
* Logistic Regression
* Model evaluation
* Confusion matrix
* Classification report

## Dataset

The dataset contains customer information such as:

* Gender
* Senior Citizen
* Partner
* Dependents
* Tenure
* Phone Service
* Internet Service
* Online Security
* Online Backup
* Device Protection
* Tech Support
* Streaming Services
* Contract
* Payment Method
* Monthly Charges
* Total Charges
* Churn

The target variable is:

```text
Churn
```

It contains two classes:

```text
Yes → Customer Churned
No  → Customer Did Not Churn
```

## Machine Learning Workflow

The project follows this workflow:

```text
Dataset
   ↓
Data Cleaning
   ↓
Exploratory Data Analysis
   ↓
Feature Engineering
   ↓
Train/Test Split
   ↓
Data Preprocessing
   ↓
Logistic Regression
   ↓
Prediction
   ↓
Model Evaluation
```

## Data Preprocessing

Numerical features are processed using StandardScaler.

Categorical features are converted into numerical values using OneHotEncoder.

A ColumnTransformer is used to apply the appropriate preprocessing to each type of feature.

The preprocessing and Logistic Regression model are combined using a Scikit-learn Pipeline.

## Feature Engineering

Two additional features are created.

### AverageMonthlySpend

Calculated using:

```text
AverageMonthlySpend = TotalCharges / tenure
```

This provides an estimate of the customer's average monthly spending.

### TotalServices

This feature counts the number of additional services used by a customer.

The services considered include:

* Online Security
* Online Backup
* Device Protection
* Tech Support
* Streaming TV
* Streaming Movies

## Model

The main classification model used in the pipeline is:

```text
Logistic Regression
```

Logistic Regression is suitable for this project because the target variable has two possible outcomes:

```text
0 → No Churn
1 → Churn
```

## Model Evaluation

The model is evaluated using:

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix

The confusion matrix helps identify:

```text
True Positive
True Negative
False Positive
False Negative
```

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

## Project Structure

```text
Customer-Churn-Prediction/
│
├── Churn(3).ipynb
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
└── README.md
```

## Conclusion

This project demonstrates a complete Machine Learning workflow for a binary classification problem.

It focuses on understanding the data, preparing different types of features, creating useful engineered features, training a Logistic Regression model, and evaluating its performance.
