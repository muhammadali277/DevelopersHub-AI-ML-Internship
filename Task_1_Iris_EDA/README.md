# Task 1: Exploring and Visualizing the Iris Dataset

## Objective

The objective of this task was to load, inspect, and visualize the Iris dataset in order to understand data trends, feature distributions, relationships between variables, and possible outliers.

## Dataset

The Iris dataset contains measurements of Iris flowers. Each record represents one flower, and the dataset includes the following features:

* sepal_length
* sepal_width
* petal_length
* petal_width
* species

The `species` column represents the flower category.

## Tools and Libraries Used

* Python
* pandas
* numpy
* matplotlib
* seaborn

## Steps Performed

1. Loaded the Iris dataset using seaborn.
2. Displayed the first few rows using `head()`.
3. Checked dataset shape and column names.
4. Used `info()` and `describe()` for data summary.
5. Checked for missing values.
6. Checked class distribution using `value_counts()`.
7. Created scatter plots to show relationships between features.
8. Created histograms to show feature distributions.
9. Created box plots to identify spread and possible outliers.
10. Created a correlation heatmap.
11. Created a pair plot to compare feature relationships.

## Key Findings

* The dataset contains 150 rows and 5 columns.
* There are no missing values in the dataset.
* Each Iris species has 50 samples, so the dataset is balanced.
* Petal length and petal width separate the species better than sepal length and sepal width.
* Setosa is clearly separated from Versicolor and Virginica.
* The correlation heatmap shows a strong positive relationship between petal length and petal width.

## Conclusion

This task helped build a strong understanding of basic Exploratory Data Analysis. The visualizations showed that petal-based features are more useful for distinguishing Iris species compared to sepal-based features.
