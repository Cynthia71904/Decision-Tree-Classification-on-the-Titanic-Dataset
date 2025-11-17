# Decision-Tree-Classification-on-the-Titanic-Dataset

# Overview

This project implements a Decision Tree model to predict passenger survival on the Titanic dataset. The workflow covers data preprocessing, model training, evaluation, and deployment using AIStudio’s visual modeling environment.

# Features

Comprehensive data cleaning (missing values, outliers, duplicates)

Encoding of categorical variables (Sex, Pclass, etc.)

Decision Tree training with configurable hyperparameters

Train–test split for unbiased evaluation

Performance metrics (Accuracy, Precision, Recall)

Support for applying the trained model to new data

# Dataset

Titanic passenger dataset
Key features include:

Numerical: Age, Fare, SibSp, Parch

Categorical: Sex, Embarked, Pclass

Target: Survived

# Workflow
1. Data Preprocessing

Handle missing/abnormal/duplicate values

Encode categorical features

Assign Survived as the label role

2. Data Splitting

70% training, 30% testing

Ensures representative evaluation

3. Model Training

Decision Tree classifier

Key hyperparameters:

max_depth

min_samples_split

Goal: balance fit and avoid overfitting

4. Model Evaluation

Metrics computed using the Performance module:

Accuracy: 81.51%

Precision: 79.44%

Recall: 94.56%

5. Model Deployment

Apply the trained model to new data

Ensure consistent feature distribution

Monitor prediction bias and errors
