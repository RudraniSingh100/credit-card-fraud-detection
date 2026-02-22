# Credit Card Fraud Detection
In this project, we tackle a classic `binary-classification` problem. Our ultimate goal is to design, train, evaluate, and compare multiple machine-learning models to detect fraudulent credit card transactions.  
This repository demonstrates a complete end-to-end workflow including data preprocessing, handling class imbalance, model training, evaluation, and Azure-ready deployment extension.

<img src="https://github.com/sssingh/credit-card-fraud-detection/blob/main/images/main-project-image.jpg?raw=true" width="800" height="300" />

## Features
⚡ Binary Classification  
⚡ Imbalanced Dataset Handling (RANDOM / SMOTE / ADASYN)  
⚡ LogisticRegression  
⚡ DecisionTree  
⚡ LinearSVC  
⚡ RandomForest  
⚡ XGBoost  
⚡ Hyperparameter Tuning (GridSearchCV)  
⚡ Cross Validation  
⚡ Python  
⚡ Scikit-Learn  
⚡ Azure Deployment Ready  

## Table of Contents

- [Introduction](#introduction) 
- [Objective](#objective)
- [Dataset](#dataset)
- [Evaluation Criteria](#evaluation-criteria)
- [Solution Approach](#solution-approach)
- [How To Use](#how-to-use)
- [License](#license)
- [Contact Me](#contact-me)
- [Credits](#credits)


## Introduction
Credit card fraud is a form of financial identity theft. It occurs when unauthorized transactions are performed using a credit card without the cardholder’s consent.

Common fraud techniques include:
- Stolen card details from discarded receipts or leaked transaction records.
- Data breaches during online transactions.
- ATM skimming devices that capture card information.
- Phishing attacks and digital identity theft.

Fraud detection is a major challenge for financial institutions due to:
- Extremely large transaction volumes
- Highly imbalanced datasets
- Evolving fraud strategies

According to the <a href="https://www.prnewswire.com/news-releases/payment-card-fraud-losses-reach-27-85-billion-300963232.html">Annual Fraud Statistics by The Nilson Report</a>, global card fraud losses reached USD 27.8 billion in 2019 and are projected to grow significantly.  

This project aims to build an intelligent fraud detection system using supervised machine learning models.

---

## Objective
The primary objective of this project is to:

- Build robust classification models to detect fraudulent transactions
- Minimize false negatives (missed fraud cases)
- Compare model performance using industry-standard evaluation metrics
- Handle severe class imbalance using resampling techniques
- Prepare the solution for scalable deployment (Azure ML compatible)

---

## Dataset
- Transactions made by European cardholders in September 2013 (2 days)
- Total Transactions: **284,807**
- Fraudulent Transactions: **492**
- Fraud Percentage: **0.172%**
- Total Features: **31**
  - 28 PCA-transformed features (`V1`–`V28`)
  - 2 original features: `Time` and `Amount`
  - 1 target column: `Class`

Target Encoding:
- `0` → Genuine Transaction
- `1` → Fraudulent Transaction

The dataset is highly imbalanced, making it a challenging real-world classification problem.

---

## Evaluation Criteria
* `roc_auc` is used as the primary metric for performance comparison
* `recall` is emphasized to reduce missed fraudulent transactions
* `precision` is monitored to reduce false alarms
* `f1-score` is evaluated for balanced performance insight

In fraud detection systems, recall plays a crucial role because missing fraudulent transactions can lead to significant financial losses.

---

## Solution Approach
- Perform Exploratory Data Analysis (EDA) to understand data distribution, correlation patterns, and class imbalance.
- Apply data preprocessing steps including scaling, train-test split, and feature normalization.
- Train multiple classification models:
  - `LogisticRegression`
  - `DecisionTree`
  - `LinearSVC`
  - `RandomForest`
  - `XGBoost`
- Apply 5-fold cross-validation and hyperparameter tuning using `GridSearchCV`.
- Compare models using `roc_auc`, `recall`, and `precision`.
- Generate balanced datasets using:
  - `Random Oversampling`
  - `SMOTE`
  - `ADASYN`
- Retrain and evaluate models on balanced datasets.
- Compare best model from imbalanced dataset vs balanced dataset.
- Select final production-ready model.

Although feature importance is analyzed, interpretability is limited due to PCA-transformed features.

---

## How To Use
1. Ensure the below-listed packages are installed
    - `sklearn`
    - `NumPy`
    - `pandas`
    - `xgboost`
    - `imblearn`
    - `matplotlib`
    - `seaborn`

2. Clone this repository:
```bash
git clone https://github.com/rudranisingh100/credit-card-fraud-detection.git

* To save the trained model, you can use the below code...
```python
    import pickle
    
    pickle.dump(model, open('model_name.pkl', 'wb'))
```

* To load the saved model you can use below code...
```python
    model =pickle.load(open('model_name.pkl', 'rb'))
```

* Predict using trained/loaded model
```python
    preds = model.predict()
```

