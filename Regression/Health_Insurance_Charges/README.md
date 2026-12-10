# Health Insurance Charges Prediction

## 📌 Project Overview

This project aims to predict individual medical insurance charges using Machine Learning Regression algorithms.

The model analyzes various personal and health-related attributes such as age, gender, BMI, number of children, smoking status, and residential region to estimate medical insurance costs.

The main objective is to understand the factors affecting insurance charges, build multiple regression models, compare their performance, and identify the best-performing model.

## 📊 Dataset Information

**Dataset:** Medical Cost Personal Dataset (Kaggle)

**Target Variable:** `charges`

The dataset contains the following features:

| Feature | Description |
|---|---|
| age | Age of the individual |
| sex | Gender of the individual |
| bmi | Body Mass Index |
| children | Number of dependent children |
| smoker | Smoking status (yes/no) |
| region | Residential region |
| charges | Individual medical insurance charges (Target) |

## 🔍 Project Workflow

### 1. Exploratory Data Analysis (EDA)

- Understanding dataset structure.
- Checking data types and statistical summaries.
- Analyzing numerical and categorical features.
- Univariate and bivariate analysis.
- Correlation analysis.
- Identifying missing values and outliers.
- Understanding the relationship between features and insurance charges.

### 2. Data Preprocessing

- Checking and handling missing values.
- Handling outliers where appropriate.
- Encoding categorical variables.
- Feature scaling where required.
- Identifying important features.
- Train-test splitting (80:20).

### 3. Feature Engineering

- Converting categorical variables into numerical format.
- Analyzing the impact of smoking status on insurance charges.
- Understanding relationships between BMI, age, and insurance costs.

### 4. Machine Learning Algorithms

The following regression algorithms are explored:

- Linear Regression
- Ridge Regression
- Lasso Regression
- Decision Tree Regressor
- Random Forest Regressor

### 5. Model Evaluation

Regression models are evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score
- Adjusted R² Score


## 🛠️ Technologies & Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🎯 Key Learning Outcomes

- Understanding regression problems.
- Performing Exploratory Data Analysis.
- Handling numerical and categorical features.
- Applying encoding and feature scaling.
- Understanding feature relationships and correlations.
- Implementing multiple regression algorithms.
- Evaluating regression model performance.
- Comparing models to select the best-performing algorithm.

## 👨‍💻 Author

**Aditya Gavali**

GitHub: [AdityaGavali1402](https://github.com/AdityaGavali1402)

---

*This project is developed for educational purposes as part of my Machine Learning learning journey.*
