# Customer Churn Prediction using Machine Learning

> End-to-end Machine Learning project for predicting telecom customer churn using Random Forest, XGBoost, SMOTE, and exploratory data analysis.

---

## Project Overview

This project focuses on predicting customer churn for a telecom company using Machine Learning techniques. The workflow covers the complete ML pipeline including data cleaning, exploratory data analysis (EDA), preprocessing, handling class imbalance, model training, evaluation, and deployment-ready model saving.

The main objective of this project is to identify customers who are likely to leave the telecom service so businesses can improve customer retention strategies and reduce revenue loss.

---

## Project Highlights

- Performed end-to-end customer churn analysis on telecom customer data
- Conducted detailed Exploratory Data Analysis (EDA) using Python visualizations
- Cleaned and preprocessed categorical and numerical features
- Applied Label Encoding for feature transformation
- Handled class imbalance using SMOTE (Synthetic Minority Oversampling Technique)
- Trained and compared multiple Machine Learning models:
  - Decision Tree
  - Random Forest
  - XGBoost
- Used Cross Validation for model performance comparison
- Achieved best performance with Random Forest Classifier
- Evaluated models using:
  - Accuracy Score
  - Confusion Matrix
  - Classification Report
- Saved trained model and encoders using Pickle for future predictions
- Built a predictive system for real-time churn prediction

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Imbalanced-learn (SMOTE)
- Pickle

---

## Key Steps in the Workflow

1. Data Loading and Understanding  
2. Data Cleaning and Missing Value Handling  
3. Exploratory Data Analysis (EDA)  
4. Feature Encoding and Preprocessing  
5. Train-Test Split  
6. Class Imbalance Handling using SMOTE  
7. Model Training and Cross Validation  
8. Model Evaluation and Performance Analysis  
9. Model Saving and Prediction System Development  

---

## Prediction System

The trained Machine Learning model predicts whether a customer is likely to churn based on customer demographics, subscription details, billing information, and service usage patterns.

### Prediction Workflow

- User/customer data is provided as input
- Data preprocessing and encoding are applied
- The trained Random Forest model analyzes customer behavior
- The system predicts:
  - **Churn = Yes** → Customer is likely to leave
  - **Churn = No** → Customer is likely to stay

---

## Sample Prediction Input

```python
sample_customer = {
    'gender': 'Female',
    'SeniorCitizen': 0,
    'Partner': 'Yes',
    'Dependents': 'No',
    'tenure': 12,
    'PhoneService': 'Yes',
    'MultipleLines': 'No',
    'InternetService': 'Fiber optic',
    'OnlineSecurity': 'No',
    'OnlineBackup': 'Yes',
    'DeviceProtection': 'No',
    'TechSupport': 'No',
    'StreamingTV': 'Yes',
    'StreamingMovies': 'Yes',
    'Contract': 'Month-to-month',
    'PaperlessBilling': 'Yes',
    'PaymentMethod': 'Electronic check',
    'MonthlyCharges': 89.5,
    'TotalCharges': 1080.6
}
```

## Sample Prediction Output

```python
Prediction: Churn
```

---

## Business Impact

This prediction system helps telecom companies:

- Identify high-risk customers early
- Improve customer retention strategies
- Reduce revenue loss caused by customer churn
- Support data-driven business decisions

---

## Model Performance

- Random Forest achieved the best overall performance among all tested models
- SMOTE helped improve prediction performance on imbalanced churn data
- Cross-validation was used to ensure model reliability and stability

---

## Model Deployment Ready

The trained model and encoders were saved using Pickle, enabling:

- Real-time predictions
- Easy deployment in web applications
- Integration with Flask/Streamlit APIs
- Future scalability for production environments

---

## Future Improvements

- Hyperparameter Tuning
- Stratified K-Fold Cross Validation
- Model Optimization to Reduce Overfitting
- Experimenting with Additional ML Algorithms
- Deployment using Flask, Streamlit, or Docker

---

## Project Outcome

The project successfully predicts whether a telecom customer is likely to churn, helping businesses improve customer retention strategies through data-driven decision-making.

---
