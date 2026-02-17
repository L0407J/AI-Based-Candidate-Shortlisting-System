# Recruitment Decision Support System (DSS) 🤖📊

## Project Overview
This project develops a Machine Learning–based Decision Support System (DSS) to automate and improve candidate shortlisting in recruitment.

The system predicts hiring outcomes using historical recruitment data and compares multiple ML models to identify the best-performing approach.

---

## Problem Statement
Manual candidate shortlisting is time-consuming and subjective.  
HR teams face large volumes of applications, making it difficult to identify top candidates efficiently.

This project builds a predictive system to improve hiring accuracy and reduce decision bias.

---

## Dataset Overview
- Source: Kaggle Recruitment Dataset
- Total Records: 1500 candidates
- Target Variable:
  - Hiring Decision (1 = Hired, 0 = Not Hired)

## Key Features:
- Age
- Gender
- Education Level
- Experience Years
- Interview Score
- Skill Score
- Personality Score
- Recruitment Strategy
- Distance from Company

---

## Tools & Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib & Seaborn
- Scikit-learn

---

## Approach

1. Data Cleaning & Preprocessing
2. Exploratory Data Analysis (EDA)
3. Feature Selection
4. Train-Test Split (80% / 20%)
5. Model Building
6. Model Evaluation & Comparison

---

## Models Implemented
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

---

## Model Performance

| Model                | Accuracy |
|----------------------|----------|
| Logistic Regression  | 86.67%   |
| Decision Tree        | 88.67%   |
| Random Forest        | **93%**  |

🏆 Best Model: Random Forest

---

## Key Insights
- Skill Score, Interview Score, and Education Level strongly influence hiring decisions.
- Aggressive recruitment strategies showed higher hiring rates.
- Around 70% of candidates were not hired, indicating class imbalance.

---

## Business Impact
- Reduces hiring time
- Improves decision accuracy
- Supports HR teams with data-driven insights
- Minimizes subjective bias in shortlisting

---

## Project Files
- Recruitment_DSS.ipynb
- recruitment_dataset.csv
- DSS_Recruitment_Presentation.pdf
- README.md

---

## Skills Demonstrated
Machine Learning | Classification Models | Model Evaluation | Feature Engineering | Decision Support Systems | HR Analytics
