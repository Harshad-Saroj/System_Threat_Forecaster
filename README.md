# System_Threat_Forecaster

This repository contains a machine learning project to forecast potential system threats using structured data.
It includes data preprocessing, exploratory data analysis (EDA), feature engineering, and multiple classification models.

## Project Overview:

The goal of this project is to build a predictive model that can classify whether a system is under threat based on various input features.
The workflow is structured as follows:

## 1. Data Loading:

Train and test datasets are loaded (train.csv, test.csv).

## 2. Exploratory Data Analysis (EDA):

- Dataset shape, null value analysis, unique value counts.
- Descriptive statistics and feature summaries.

## 3. Visualizations:

- Target variable distribution
- Correlation heatmaps
- Numerical feature histograms
- Categorical feature distributions

## 4. Feature Engineering & Preprocessing

- Handling missing values.
- Encoding categorical features (OneHotEncoding).
- Scaling numerical variables.

## 4. Modeling

Several machine learning models were implemented and evaluated:
1. Logistic Regression (baseline)
2. Stochastic Gradient Descent (SGD)
3. Naive Bayes
4. LightGBM (best performing)
Metrics: Accuracy, confusion matrix, precision, recall, F1-score.


## Tech Stack

- Languages: Python
- Libraries:
1. Data Handling: pandas, numpy
2. Visualization: matplotlib, seaborn
3. Machine Learning: scikit-learn

## Results

- Logistic Regression provided a baseline for comparison.
- SGD and Naive Bayes were implemented for experimentation.
- LightGBM achieved the best accuracy of ~0.63 on the validation/test set.
- Visual analysis showed which features contributed most to predictions.
