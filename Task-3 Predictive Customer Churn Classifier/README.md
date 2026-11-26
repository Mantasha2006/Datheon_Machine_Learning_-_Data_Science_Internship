Customer Churn Classification

Project Overview

In this project, I worked on the Telco Customer Churn dataset to predict whether a customer is likely to churn.

I cleaned the data, converted "TotalCharges" into numeric format, handled missing values, encoded categorical features using OneHotEncoder, and handled class imbalance using SMOTE.

I trained Random Forest and XGBoost classifiers and evaluated their performance using ROC-AUC, cross-validation, confusion matrix, ROC curve, and feature importance.

Dataset

- Dataset: Telco Customer Churn
- Rows: 7043
- Original columns: 21
- Target column: "Churn"

Steps Performed

- Data cleaning and inspection
- Converted "TotalCharges" to numeric
- Handled missing values
- Removed "customerID"
- Applied OneHotEncoder to categorical features
- Checked class imbalance
- Applied SMOTE to balance the training data
- Trained Random Forest Classifier
- Trained XGBoost Classifier
- Applied 5-fold cross-validation
- Evaluated models using ROC-AUC
- Created confusion matrices
- Created ROC curve
- Created Top 10 Feature Importance chart

Model Results

Model| ROC-AUC
Random Forest| 0.81
XGBoost| 0.82

The cross-validation ROC-AUC mean for Random Forest was approximately 0.9346.

Visualizations

- Random Forest Confusion Matrix
- XGBoost Confusion Matrix
- ROC Curve
- Top 10 Feature Importance

Conclusion

This project helped me understand how classification models can be used to predict customer churn. I learned about data preprocessing, categorical encoding, class imbalance, SMOTE, model training, cross-validation, ROC-AUC, and feature importance.