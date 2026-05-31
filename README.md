# Credit Card Fraud Detection using Machine Learning

## Project Overview

This project focuses on detecting fraudulent credit card transactions using Machine Learning techniques. Credit card fraud is a major challenge in the financial sector, and the ability to identify suspicious transactions accurately can help reduce financial losses and improve security.

The project uses a Logistic Regression model trained on a balanced dataset to classify transactions as either legitimate or fraudulent.

---

## Problem Statement

Credit card transaction datasets are highly imbalanced because fraudulent transactions represent only a small percentage of all transactions. Traditional classification models may perform poorly on such datasets.

The objective of this project is to build a machine learning model that can accurately distinguish fraudulent transactions from legitimate ones.

---

## Dataset

The dataset contains anonymized credit card transactions made by European cardholders.

### Features

* Time
* Amount
* V1 to V28 (PCA-transformed features)
* Class (Target Variable)

### Target Variable

* **0** → Legitimate Transaction
* **1** → Fraudulent Transaction

Dataset Source:

https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

---

## Technologies Used

* Python
* NumPy
* Pandas
* Scikit-Learn
* Google Colab

---

## Machine Learning Workflow

1. Data Collection
2. Data Exploration
3. Data Preprocessing
4. Handling Imbalanced Data
5. Train-Test Split
6. Model Training using Logistic Regression
7. Model Evaluation

---

## Model Used

### Logistic Regression

Logistic Regression was used as the classification algorithm to identify fraudulent transactions. The model was trained and evaluated on a balanced dataset obtained through under-sampling.

---

## Evaluation Metrics

The following metrics were used to evaluate model performance:

* Accuracy Score
* Confusion Matrix
* Precision
* Recall
* F1-Score
* Classification Report

---

## Results

### Accuracy

| Metric            | Score  |
| ----------------- | ------ |
| Training Accuracy | 94.54% |
| Testing Accuracy  | 92.89% |

### Classification Report

| Class                      | Precision | Recall | F1-Score |
| -------------------------- | --------- | ------ | -------- |
| Legitimate Transaction (0) | 0.89      | 0.98   | 0.93     |
| Fraudulent Transaction (1) | 0.98      | 0.88   | 0.92     |

### Confusion Matrix


[[97  2]
 [12 86]]


### Key Findings

* Achieved approximately **93% test accuracy**.
* Detected fraudulent transactions with **98% precision**.
* Maintained balanced classification performance with an overall **F1-score of 93%**.
* Training and testing accuracies are close, indicating minimal overfitting.

---

## Project Structure

Credit-Card-Fraud-Detection/
│
├── dataset/
│   └── dataset_link.txt
│
├── images/
│
├── .gitignore
├── Credit_Card_Fraud_Detection.ipynb
├── README.md
└── requirements.txt
---

## Future Improvements

* Implement Random Forest Classifier
* Implement XGBoost Classifier
* Apply SMOTE for handling class imbalance
* Perform Hyperparameter Tuning
* Deploy the model using Streamlit

---

## Author

Raghuvendra Kumar