# Diabetes Prediction Using Machine Learning

## 📌 Project Overview

This project aims to predict whether a person is diabetic or non-diabetic using Machine Learning classification algorithms.

The model analyzes medical and lifestyle-related attributes such as age, gender, BMI, hypertension, heart disease, HbA1c level, and blood glucose level to predict the possibility of diabetes.

The main objective is to build and evaluate different classification models and identify an effective approach for diabetes prediction.

## 📊 Dataset Information

**Dataset:** Diabetes Prediction Dataset (Kaggle)

**Target Variable:** `diabetes`

- `0` – Non-Diabetic
- `1` – Diabetic

### Features

| Feature | Description |
|---|---|
| gender | Gender of the individual |
| age | Age of the individual |
| hypertension | Whether the person has hypertension |
| heart_disease | Whether the person has heart disease |
| smoking_history | Smoking history |
| bmi | Body Mass Index |
| HbA1c_level | HbA1c level |
| blood_glucose_level | Blood glucose level |
| diabetes | Target variable |

## 🔍 Project Workflow

### 1. Exploratory Data Analysis (EDA)
- Understanding dataset structure.
- Checking data types and statistical summaries.
- Analyzing target variable distribution.
- Univariate and bivariate analysis.
- Correlation analysis.
- Identifying missing values and outliers.

### 2. Data Preprocessing
- Handling missing values using:
  - Median imputation for numerical features.
  - Most frequent imputation for categorical features.
- Encoding categorical variables using OneHotEncoder.
- Feature scaling using StandardScaler.
- Train-test splitting (80:20).
- Stratified sampling to maintain target distribution.

### 3. Machine Learning Models

The following classification algorithms are implemented:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- K-Nearest Neighbors (KNN)

### 4. Model Evaluation

Models are evaluated using the following performance metrics:

- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report
- ROC-AUC Score


## 🛠️ Technologies & Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook


## 👨‍💻 Author

**Aditya Gavali**

GitHub: [AdityaGavali1402](https://github.com/AdityaGavali1402)
