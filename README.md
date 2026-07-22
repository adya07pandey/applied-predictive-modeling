#  Applied Predictive Modeling

This repository contains my MachineHack competition solutions.

##  Competitions

| Competition | Solution |
|-------------|----------|
|  E-commerce Product Rating Prediction | **This README** |
|  AI Tool Usage Prediction | [View README](ai_tool_usage.md) |
|  Fuel Efficiency Prediction | [View README](fuel_efficiency.md) |

# E-commerce Product Rating Prediction

> 🥈 **MachineHack Rank 2** | **Final RMSE: 1.10**

## Competition

- **Platform:** MachineHack
- **Competition:** E-commerce Product Rating Prediction
- **Competition Link:** https://machinehack.com/hackathons/ecommerce_product_rating_prediction
- **Evaluation Metric:** RMSE
  
Built an end-to-end machine learning pipeline to predict e-commerce product ratings from structured metadata and textual product information using extensive feature engineering, text preprocessing, and regression models.

---

# Dataset

- Product Title
- Store
- Product Details
- Category
- Product Rating (Target)

---

# Objective

Predict the product rating for unseen products while minimizing **Root Mean Squared Error (RMSE).**

---

# Exploratory Data Analysis

- Analysed missing values
- Studied target distribution
- Compared feature importance using Random Forest
- Evaluated correlation between engineered features and target
- Benchmarked multiple regression algorithms

---

# Data Preprocessing

### Structured Data

- Removed samples with missing store information
- Filled missing numerical values
- Label encoded categorical variables
- Converted date fields into numerical features

### Text Preprocessing

- URL removal
- Email removal
- Phone number removal
- HTML removal
- Emoji removal
- Special character cleaning
- Escape sequence removal
- Contraction expansion
- Lowercase normalization
- Unit normalization
- Stopword removal
- Digit removal
- Duplicate word removal
- Store name removal from product titles

---

# Feature Engineering

### Text Features

- Details word count
- Title word count
- Cleaned product titles
- Phone model extraction using Regex

### Statistical Features

- Store-wise mean product rating
- Frequency-based phone model extraction

### Product Metadata Features

- Extracted product color from Details
- Color normalization
- Color extraction from Title
- Extracted Date First Available
- Converted launch date into release year

### Parsed Structured Features

Parsed nested product information from the `Details` column including:

- Color
- Compatible Phone Models
- Date First Available

---

# Models Evaluated

- Linear Regression
- Ridge Regression
- Lasso Regression
- ElasticNet
- Decision Tree
- Random Forest
- Extra Trees
- Gradient Boosting
- AdaBoost
- KNN Regressor
- Support Vector Regressor
- XGBoost
- LightGBM
- CatBoost

---

# Feature Importance

Random Forest feature importance identified the most influential features:

- Store Mean Rating
- Product Details
- Product Title
- Details Word Count
- Phone Models
- Product Color
- Release Year

---

# Evaluation Metric

- Root Mean Squared Error (RMSE)

---

# Results

 MachineHack Rank **2**
- Final Competition RMSE **1.10**

---

# 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- LightGBM
- CatBoost
- Matplotlib
- NLTK
- Regex

---

# Repository Structure

```
├── E-commerce Product Rating Prediction.ipynb
├── Train.csv
├── Test.csv
├── submission.csv
└── README.md
```

---

# Key Learnings

- Feature engineering had a larger impact than simply changing the regression model.
- Cleaning textual metadata significantly improved prediction quality.
- Parsing structured information from nested product details created highly informative features.
- Store-level statistical features proved to be among the strongest predictors.
- Benchmarking multiple regression algorithms helped identify the most suitable model for the competition.
