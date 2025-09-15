**📊 Customer Churn Prediction**
his project aims to predict customer churn using machine learning models based on a telecom customer dataset. It involves data preprocessing, model training, cross-validation, hyperparameter tuning, evaluation using ROC curves, and feature importance visualization.

**📁 Dataset**
The dataset used is a sample telecom churn dataset (churn.csv) with features like:

Call minutes, charges (day/evening/night/international)

Customer service calls

International and voicemail plans

Churn label (target)

**🔍 Project Workflow****
**1. Data Preprocessing**
Categorical features like "Int'l Plan" and "VMail Plan" were converted to boolean values.

Features were standardized using StandardScaler.

Irrelevant columns like Phone, State, Area Code were dropped.
**
2. Target Variable**
The target column Churn? was converted to binary format: True. → 1, False. → 0.

**3. Models Used**
Support Vector Classifier (SVC)

Random Forest Classifier

K-Nearest Neighbors (KNN)

Cross-validation (5-fold) was used to evaluate each model’s accuracy.

**4. Evaluation Metrics**
Accuracy

Confusion Matrix

Classification Report

ROC Curve & AUC
