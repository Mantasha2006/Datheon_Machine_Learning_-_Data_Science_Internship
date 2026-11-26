# Datheon Machine Learning & Data Science Internship

This repository contains my completed projects for the Datheon Machine Learning & Data Science Internship.

I completed 3 tasks covering classification, regression, and customer churn prediction. Through these projects, I practiced data preprocessing, feature engineering, machine learning model training, model evaluation, and data visualization.

Tasks Completed

Task 1 — Iris Multi-Class Classification

In this project, I worked on the Iris dataset to classify flowers into different species.

Steps performed:

- Data inspection and cleaning
- Checked missing values and duplicates
- Exploratory data analysis
- Data visualization
- Train-test split
- Feature scaling using StandardScaler
- Logistic Regression
- Decision Tree Classifier
- Model evaluation using Accuracy, Precision, Recall and F1-score
- Confusion Matrix
- Pairplot
- Decision Boundary
- Model comparison

Result:

- Logistic Regression Accuracy: 93.33%
- Decision Tree Accuracy: 93.33%

---

Task 2 — Real Estate Price Prediction

In this project, I worked on the California Housing dataset to predict house prices.

Steps performed:

- Data cleaning and inspection
- Handled missing values using median imputation
- Checked duplicates
- Correlation analysis and heatmap
- Created interaction/features:
  - "rooms_per_household"
  - "bedrooms_per_room"
  - "population_per_household"
- Encoded categorical features
- Standardized features using StandardScaler
- Linear Regression
- Ridge Regression
- Lasso Regression
- GridSearchCV for Ridge and Lasso
- Compared models using MAE, RMSE and R²
- Actual vs Predicted plot
- Residual Error Distribution plot

Best Result:

- Lasso GridSearchCV
- MAE: 50833.34
- RMSE: 72522.29
- R²: 0.5986

---

Task 3 — Customer Churn Classification

In this project, I worked on the Telco Customer Churn dataset to predict customer churn.

Steps performed:

- Data inspection and cleaning
- Converted "TotalCharges" into numeric format
- Handled missing values
- Removed "customerID"
- Encoded categorical features using OneHotEncoder
- Checked class imbalance
- Applied SMOTE to balance the training data
- Random Forest Classifier
- XGBoost Classifier
- 5-fold cross-validation
- ROC-AUC evaluation
- ROC Curve
- Confusion Matrix
- Top 10 Feature Importance

ROC-AUC Results:

- Random Forest: 0.81
- XGBoost: 0.82


Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)
- XGBoost
- Jupyter Notebook

Conclusion

These three projects helped me gain practical experience in machine learning and data science.

I learned how to clean and preprocess datasets, handle missing values, encode categorical data, handle class imbalance, train different machine learning models, tune models, use cross-validation, and evaluate model performance using different metrics and visualizations.

This internship helped me improve my understanding of the complete machine learning workflow from data preprocessing to model evaluation.
