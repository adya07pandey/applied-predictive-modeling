# 🤖 AI Tool Usage Prediction

> MachineHack Weekly Hackathon

Developed a machine learning pipeline to predict AI tool usage hours from developer productivity metrics. The solution combined data cleaning, feature scaling, missing value prediction, multi-stage classification, and ensemble learning to improve prediction quality.

---

## 🏆 Competition

- **Platform:** MachineHack
- **Competition:** AI Tool Usage Prediction
- **Competition Link:** [https://machinehack.com/hackathons/ai_tool_usage_prediction](https://machinehack.com/hackathons/predicting_ai_tool_usage_hours)
- **Evaluation Metric:** R² Score

---

# Dataset

The dataset contains developer productivity metrics and behavioral features used to predict AI tool usage hours.

<p align="center">
  <img src="images/tool_usage.png" alt="Dataset Preview" width="900"/>
</p>

---

# Objective

Predict **AI Tool Usage Hours** from developer productivity metrics while maximizing the **R² Score**.

---

# Exploratory Data Analysis

- Analysed missing values
- Identified invalid numerical entries
- Studied feature distributions
- Compared feature importance
- Evaluated multiple machine learning models

---

# Data Preprocessing

### Missing Value Handling

- Removed incomplete records
- Detected invalid development coding hours
- Predicted missing development coding hours using regression models

### Outlier Handling

- Detected outliers using Z-Score
- Replaced extreme values with feature means

### Feature Scaling

- Standardized numerical features using StandardScaler

### Encoding

- Applied Label Encoding to categorical variables

---

# Feature Engineering

### Data Cleaning

- Corrected invalid coding hour values
- Built a cleaned training dataset for downstream modeling

### Target Transformation

- Rounded target values to discrete intervals
- Split target distribution into low and high usage groups
- Trained specialized models for different prediction ranges

---

# Models Evaluated

## Regression Models

- Linear Regression
- Ridge Regression
- Lasso Regression
- ElasticNet
- Decision Tree
- Random Forest
- Extra Trees
- Gradient Boosting
- AdaBoost
- Support Vector Regressor
- KNN Regressor
- XGBoost
- LightGBM
- CatBoost

## Classification Models

- Logistic Regression
- Decision Tree
- Random Forest
- Extra Trees
- AdaBoost
- Support Vector Classifier
- KNN Classifier

---

# Ensemble Strategy

The final predictions were generated using a multi-stage approach:

- Predicted missing feature values using regression
- Trained separate classifiers for different AI usage ranges
- Combined predictions from multiple classifiers using weighted ensembling

---

# Evaluation Metric

- R² Score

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
- SciPy

---

# Key Learnings

- Predicting missing feature values before training improved data quality.
- Handling outliers produced more stable models.
- Splitting the target distribution into separate prediction ranges improved specialization.
- Combining multiple classifiers through weighted ensembling generated more robust predictions.
- Proper preprocessing had a larger impact than simply changing the underlying model.
