# Task 3: Heart Disease Prediction

## Objective

The objective of this task was to build a machine learning model that predicts whether a person is at risk of heart disease based on medical features.

## Dataset

The dataset used is a Heart Disease dataset downloaded from Kaggle. It contains medical features such as age, sex, chest pain type, resting blood pressure, cholesterol, fasting blood sugar, resting ECG, maximum heart rate, exercise-induced angina, and oldpeak.

The original dataset contained a `num` column. This column was converted into a binary `target` column:

* 0: No heart disease
* 1: Heart disease

## Problem Type

This is a binary classification problem because the model predicts one of two possible classes: heart disease or no heart disease.

## Tools and Libraries Used

* Python
* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn

## Steps Performed

1. Loaded the dataset using pandas.
2. Displayed the first few rows using `head()`.
3. Checked dataset shape, column names, and data types.
4. Checked summary statistics using `describe()`.
5. Checked missing values and duplicate rows.
6. Converted the `num` column into a binary `target` column.
7. Performed Exploratory Data Analysis using count plots, histograms, box plots, and correlation heatmap.
8. Separated features and target variable.
9. Encoded categorical features using one-hot encoding.
10. Split the data into training and testing sets.
11. Applied feature scaling for Logistic Regression.
12. Trained Logistic Regression and Decision Tree models.
13. Evaluated models using accuracy, classification report, confusion matrix, and ROC-AUC.
14. Visualized feature importance using the Decision Tree model.

## Models Applied

* Logistic Regression
* Decision Tree Classifier

## Evaluation Metrics

* Accuracy
* Confusion Matrix
* Classification Report
* ROC-AUC Score

## Key Findings

* The dataset was cleaned and prepared for binary classification.
* Logistic Regression and Decision Tree models were trained successfully.
* The confusion matrix helped identify correct and incorrect predictions.
* ROC-AUC was used to evaluate how well the model separated the two classes.
* Feature importance showed which features contributed more to prediction in this dataset.

## Conclusion

This task demonstrated the complete machine learning workflow for a binary classification problem. It included data preprocessing, EDA, feature encoding, model training, evaluation, and interpretation.
