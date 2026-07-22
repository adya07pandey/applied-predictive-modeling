# 🚀 Fuel Efficiency Prediction Challenge

> MachineHack Weekly Hackathon

Built a machine learning pipeline to predict vehicle fuel efficiency (km/L) using vehicle specifications and engineered statistical features. The solution focused on feature engineering through grouped target statistics, model benchmarking, and cross-validation.

---

## Competition

- **Platform:** MachineHack
- **Competition:** Fuel Efficiency Prediction Challenge
- **Competition Link:** https://machinehack.com/hackathons/fuel_efficiency_prediction_challenge
- **Evaluation Metric:** RMSE

---

# Dataset

The dataset contains vehicle specifications and ownership details used to predict fuel efficiency.

<p align="center">
  <img src="images/fuel_efficiency.png" alt="Dataset Preview" width="900"/>
</p>

---

# Objective

Predict the **fuel_efficiency_kmpl** of vehicles using structured vehicle attributes while minimizing **Root Mean Squared Error (RMSE).**

---

# Exploratory Data Analysis

- Analysed feature distributions
- Compared feature importance using Random Forest
- Studied feature correlations
- Evaluated grouped statistical features
- Benchmarked multiple regression algorithms using cross-validation

---

# Data Preprocessing

### Structured Data

- Handled missing values using mean imputation
- Label encoded categorical variables
- Applied Min-Max Scaling on numerical features

---

# Feature Engineering

### Statistical Features

- Exhaustively searched feature combinations
- Created grouped target mean feature (`key1`)
- Tested every possible combination of categorical and numerical attributes
- Selected the best-performing feature combination based on RMSE

### Composite Features

Created combined keys using:

- Engine Capacity
- Fuel Category
- Owner Count
- Car Brand
- Transmission Type
- Exterior Color

These grouped features captured hidden relationships between vehicle specifications and fuel efficiency.

---

# Models Evaluated

- Linear Regression
- Ridge Regression
- Lasso Regression
- ElasticNet
- Huber Regressor
- Decision Tree
- Random Forest
- Extra Trees
- Bagging Regressor
- Gradient Boosting
- AdaBoost
- KNN Regressor
- Support Vector Regressor
- XGBoost
- LightGBM
- CatBoost
- MLP Regressor

---

# Validation Strategy

- 5-Fold Cross Validation
- RMSE Evaluation
- Model comparison based on average validation score

---

# Feature Importance

Top contributing features included:

- Group Mean Feature (`key1`)
- Exterior Color
- Composite Vehicle Key
- Car Brand
- Transmission Type
- Owner Count
- Engine Capacity
- Fuel Category

---

# Evaluation Metric

- Root Mean Squared Error (RMSE)

---

# Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- LightGBM
- CatBoost
- Matplotlib
- Seaborn

---

# Key Learnings

- Group-based statistical features significantly improved prediction performance.
- Exhaustive feature combination search helped identify highly informative feature interactions.
- Cross-validation provided a reliable estimate of model performance.
- Careful feature engineering proved more impactful than simply switching regression algorithms.
