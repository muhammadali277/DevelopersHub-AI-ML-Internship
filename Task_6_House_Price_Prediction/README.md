# Task 6: House Price Prediction

## Objective

The objective of this task was to predict house prices using property-related features such as number of bedrooms, bathrooms, living area, lot size, floors, condition, view, and location.

## Dataset

The dataset was downloaded from Kaggle and contains house sale records with the following features:

- date
- price
- bedrooms
- bathrooms
- sqft_living
- sqft_lot
- floors
- waterfront
- view
- condition
- sqft_above
- sqft_basement
- yr_built
- yr_renovated
- street
- city
- statezip
- country

The target variable is `price`.

## Problem Type

This is a regression problem because the model predicts a continuous numerical value: house price.

## Tools and Libraries Used

- Python
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## Steps Performed

1. Loaded the dataset using pandas.
2. Displayed the first few rows using `head()`.
3. Checked dataset shape, column names, and data types.
4. Checked summary statistics using `describe()`.
5. Checked missing values and duplicate rows.
6. Analyzed categorical columns using unique value counts.
7. Removed rows where house price was 0 because these values were unrealistic.
8. Performed Exploratory Data Analysis using histograms, scatter plots, box plots, bar plots, and correlation heatmap.
9. Dropped unnecessary columns such as date, street, statezip, and country.
10. Kept city as a location feature and encoded it using one-hot encoding.
11. Split the data into training and testing sets.
12. Applied feature scaling for Linear Regression.
13. Trained Linear Regression and Gradient Boosting Regressor models.
14. Evaluated models using MAE, RMSE, and R2 Score.
15. Compared actual vs predicted house prices.
16. Visualized feature importance using Gradient Boosting.

## Models Applied

- Linear Regression
- Gradient Boosting Regressor

## Evaluation Metrics

- Mean Absolute Error
- Root Mean Squared Error
- R2 Score

## Key Findings

- The dataset contained 49 rows with price equal to 0, which were removed before model training.
- Living area showed a positive relationship with house price.
- Location played an important role in house pricing.
- Features such as sqft_living, sqft_above, bathrooms, view, and city-based features were useful for prediction.
- Gradient Boosting was used as a stronger model because it can capture non-linear relationships.

## Conclusion

This task demonstrated the complete regression workflow, including data cleaning, EDA, categorical encoding, model training, evaluation, and feature importance analysis.