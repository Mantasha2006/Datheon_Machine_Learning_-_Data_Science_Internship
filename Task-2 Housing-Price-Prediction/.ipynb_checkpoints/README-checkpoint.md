Real Estate Housing Price Prediction

## Project Overview

This project was completed as part of the Datheon Machine Learning & Data Science Internship.

The objective is to predict median house values using the California Housing dataset and compare different regression models based on MAE, RMSE, and R².

## Objectives

- Handle missing values
- Perform correlation analysis
- Create a correlation heatmap
- Engineer interaction/ratio features
- Encode categorical features
- Standardize continuous features
- Train regression models
- Apply Ridge and Lasso regularization
- Tune Ridge and Lasso using GridSearchCV
- Compare model performance
- Visualize Actual vs Predicted values
- Analyze residual error distribution

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset

The project uses the California Housing dataset.

The dataset contains housing-related features such as:

- Longitude
- Latitude
- Housing Median Age
- Total Rooms
- Total Bedrooms
- Population
- Households
- Median Income
- Ocean Proximity
- Median House Value

## Data Preprocessing

The following preprocessing steps were performed:

1. Checked the dataset structure and data types.
2. Identified missing values in "total_bedrooms".
3. Imputed missing values using the median.
4. Checked for duplicate records.
5. Performed correlation analysis and created a heatmap.
6. Created engineered features:
   - "rooms_per_household"
   - "bedrooms_per_room"
   - "population_per_household"
7. Encoded the categorical "ocean_proximity" feature using one-hot encoding.
8. Split the data into training and testing sets.
9. Standardized the features using "StandardScaler".

## Models Used

1. Linear Regression

Used as the baseline regression model.

2. Ridge Regression

Ridge Regression was used with L2 regularization to help handle multicollinearity.

3. Lasso Regression

Lasso Regression was used with L1 regularization.

4. Ridge GridSearchCV

GridSearchCV was used to search for the best alpha value for Ridge Regression.

5. Lasso GridSearchCV

GridSearchCV was used to search for the best alpha value for Lasso Regression.

## Visualizations

The project includes:

- Correlation Heatmap
- Actual vs Predicted House Price Plot
- Residual Error Distribution Curve

## Best Model

Based on the evaluation metrics, Lasso GridSearchCV achieved the best overall performance among the evaluated models.

Its performance was:

- MAE: 50833.34
- RMSE: 72522.29
- R²: 0.5986



## Conclusion

This project demonstrates a complete machine learning regression workflow, including data preprocessing, feature engineering, model training, hyperparameter tuning, model comparison, and residual analysis.

The project helped evaluate how Linear Regression, Ridge, and Lasso models perform on the California Housing dataset and how hyperparameter tuning can improve model performance.