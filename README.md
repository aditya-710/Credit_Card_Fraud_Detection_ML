# AI Fraud Detection System & Power BI Dashboard

A machine learning project that detects fraudulent credit card transactions using Logistic Regression and presents business insights through an interactive Power BI dashboard.

---

## Project Overview

This project analyzes highly imbalanced credit card transaction data to identify fraudulent activities using machine learning techniques.

The project includes:

- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Fraud vs Genuine transaction analysis
- Logistic Regression model development
- Model evaluation using classification metrics
- Power BI dashboard visualization
- Business insights and recommendations

---

## Tools & Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Jupyter Notebook
- Power BI

---

## Dataset Information

- Total Transactions: 284,807
- Fraud Transactions: 492
- Genuine Transactions: 284,315
- Fraud Percentage: 0.17%
- Dataset Type: Highly Imbalanced Binary Classification

---

## Machine Learning Model

### Algorithm Used

- Logistic Regression

### Model Performance

| Metric | Value |
|----------|---------|
| Accuracy | 99.90% |
| Precision (Fraud) | 0.82 |
| Recall (Fraud) | 0.52 |
| F1-Score (Fraud) | 0.64 |

---

## Confusion Matrix

![Confusion Matrix](screenshots/confusion_matrix.png)

The model correctly classified most genuine transactions while successfully identifying a significant portion of fraudulent activities.

---

## Fraud Distribution Analysis

![Fraud Distribution](screenshots/fraud_distribution.png)

The dataset is extremely imbalanced, with only 0.17% fraudulent transactions compared to 99.83% genuine transactions.

---

## Transaction Amount Distribution

![Transaction Distribution](screenshots/transaction_distribution.png)

Most transactions involve relatively small amounts, while a few large-value transactions create a long-tail distribution.

---

## Power BI Dashboard

![Power BI Dashboard](screenshots/powerbi_dashboard.png)

### Dashboard Highlights

The dashboard provides:

- Total transactions processed
- Total transaction value analysis
- Fraud vs genuine transaction distribution
- Average transaction amount by class
- Class-wise transaction counts

### Key Business Insights

- Total Transactions Processed: 284.8K
- Total Transaction Value: 25.16M
- Fraud Transactions: 0.17%
- Genuine Transactions: 99.83%
- Average Fraud Transaction Amount: ~122
- Average Genuine Transaction Amount: ~88

The analysis indicates that fraudulent transactions generally involve higher average amounts than genuine transactions.

---

## Business Recommendations

Based on the analysis:

- High-value transactions should undergo additional verification checks.
- Real-time fraud monitoring systems should be implemented.
- Class imbalance handling techniques can further improve fraud detection performance.
- Ensemble learning methods may increase fraud recall rates.

---

## Skills Demonstrated

This project demonstrates practical experience in:

- Machine Learning
- Logistic Regression
- Fraud Detection
- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Classification Metrics
- Data Visualization
- Power BI Dashboard Development
- Business Intelligence Reporting

---

## Author

**Aditya Kumar**

BBA First Class.