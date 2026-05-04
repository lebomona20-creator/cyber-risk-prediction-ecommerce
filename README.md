# Cyber Risk Prediction System for E-Commerce Users

## 📌 Overview
This project applies data science and machine learning techniques to detect and predict cybersecurity risks in an e-commerce environment using user behavioural data.

A logistic regression model is trained to classify users as either safe or high-risk based on login behaviour, account attributes, and transaction patterns. A Power BI dashboard is also used to visualise risk insights.

---

## 🧠 Problem Statement
E-commerce platforms face increasing cybersecurity threats such as account breaches and unauthorized access. Traditional methods are reactive — this project builds a predictive approach using data science.

---

## 📊 Dataset
A synthetic dataset was created containing user behaviour features such as:
- login_attempts  
- failed_logins  
- account_age_days  
- transaction_count  
- password_strength  
- device_type  
- breach_flag (target variable)

---

## ⚙️ Tools Used
- Python (Pandas, NumPy, Scikit-learn)
- Power BI
- Matplotlib / Seaborn

---

## 🔍 Methodology
- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering (failed_ratio)
- Logistic Regression Model
- Model Evaluation

---

## 📈 Results
- Model Type: Logistic Regression  
- Target: breach_flag  
- Evaluation: Accuracy, Precision, Recall  

---

## 📊 Dashboard
Power BI dashboard provides:
- Risk distribution overview
- Failed login vs breach analysis
- Password strength risk patterns

---

## 💡 Key Insights
- Failed login ratio is the strongest predictor of breach risk
- Weak passwords significantly increase vulnerability
- Newer accounts show higher risk patterns

---

## 🚀 Future Improvements
- Try Random Forest / XGBoost
- Handle class imbalance (SMOTE)
- Deploy model as API
