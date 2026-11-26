Iris Multi-Class Classification

### Project Overview

This project is part of my Machine Learning & Data Science Internship.

The objective of this project is to build a supervised machine learning model to classify Iris flowers into three different species based on their sepal and petal measurements.

The three species are:

- Setosa
- Versicolor
- Virginica

Two machine learning algorithms were implemented and compared:

- Logistic Regression
- Decision Tree Classifier

---

### Objectives

- Explore and understand the Iris dataset
- Perform basic data preprocessing
- Check for missing and duplicate values
- Analyze the distribution of different species
- Visualize relationships between features
- Split the dataset into training and testing sets
- Normalize features using StandardScaler
- Train Logistic Regression and Decision Tree models
- Generate predictions
- Evaluate model performance
- Visualize confusion matrices
- Visualize the decision boundary
- Compare the performance of both models

---

### Dataset

The Iris dataset contains 150 observations and 5 columns.

Features

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

Target

- Species

The dataset contains three classes with 50 observations each:

- Setosa
- Versicolor
- Virginica

---

### Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

### Project Workflow

1. Data Loading

The dataset was loaded into a Pandas DataFrame.

2. Data Exploration

The dataset was examined using:

- "head()"
- "info()"
- "describe()"
- Missing-value checking
- Duplicate checking
- Class distribution analysis

3. Data Visualization

Different visualizations were created to understand the relationships between the features.

A Seaborn pairplot was also used to visualize the separation between the three Iris species.

4. Train-Test Split

The dataset was divided into training and testing sets using an 80:20 ratio.

Stratified splitting was used to maintain the class distribution.

5. Feature Scaling

"StandardScaler" was used to standardize the features for Logistic Regression.

6. Model Training

Two classification models were trained:

Logistic Regression

Decision Tree Classifier

7. Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

8. Visualizations

Confusion matrix heatmaps were created for both models.

A decision boundary visualization was also created using petal length and petal width.

9. Model Comparison

The performance of Logistic Regression and Decision Tree was compared using their evaluation metrics.

---

### Results

The models performed well on the Iris classification task.

The detailed evaluation results are available in:

"model_comparison.csv"

Prediction results are available in:

"prediction_results.csv"

---


### Conclusion

This project demonstrates a complete supervised machine learning workflow, starting from data exploration and preprocessing to model training, evaluation, visualization, and model comparison.

Both Logistic Regression and Decision Tree were able to classify the Iris species effectively. The evaluation metrics and confusion matrices were used to understand and compare their performance.

The project also helped demonstrate how feature scaling, model evaluation, and decision-boundary visualization can be applied in a practical classification problem.