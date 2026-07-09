# 🏦 Loan Approval Prediction using Machine Learning

> An end-to-end Machine Learning project that predicts whether a loan application should be **Approved** or **Rejected** using applicant financial and personal information.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?logo=scikitlearn)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical-blue?logo=numpy)
![License](https://img.shields.io/badge/License-MIT-green)

---

# 🚀 Project Highlights

- 🎯 **98.24% Test Accuracy**
- 🌲 Best Model: **Random Forest Classifier**
- 🔄 **5-Fold Cross Validation**
- ⚙️ Hyperparameter Tuning using **GridSearchCV**
- 🧩 Built using **Scikit-learn Pipelines**
- 📊 Feature Importance Analysis
- 💾 Model saved for deployment
- 🌐 Ready for Streamlit deployment

---

# 📌 Problem Statement

Loan approval is one of the most important decisions made by financial institutions. Banks evaluate multiple factors such as income, CIBIL score, assets, and loan amount before approving a loan.

The goal of this project is to build a Machine Learning model capable of predicting loan approval accurately based on applicant information.

---

# 📂 Dataset

The dataset contains information about applicants including:

- Number of Dependents
- Education
- Self Employment Status
- Annual Income
- Loan Amount
- Loan Term
- CIBIL Score
- Residential Assets
- Commercial Assets
- Luxury Assets
- Bank Assets

### Target Variable

**Loan Status**

- Approved
- Rejected

---

# 🔄 Machine Learning Workflow

```
Business Understanding
        │
        ▼
Data Loading
        │
        ▼
Data Cleaning
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Data Preprocessing
        │
        ▼
Train-Test Split
        │
        ▼
Pipeline Creation
        │
        ▼
Model Training
        │
        ▼
Cross Validation
        │
        ▼
GridSearchCV
        │
        ▼
Model Evaluation
        │
        ▼
Feature Importance Analysis
        │
        ▼
Deployment
```

---

# 🧹 Data Preprocessing

✔ Removed unnecessary `loan_id`

✔ Checked missing values

✔ Checked duplicate records

✔ Checked class imbalance

✔ One-Hot Encoding

✔ ColumnTransformer

✔ Train-Test Split (Stratified)

✔ Scikit-learn Pipelines

---

# 🤖 Models Compared

| Model | Cross Validation Accuracy |
|----------------------|----------------:|
| 🌲 Random Forest | **97.89%** |
| 🌳 Decision Tree | 97.86% |
| SVM | 93.94% |
| Logistic Regression | 91.19% |
| KNN | 90.07% |

Random Forest produced the highest validation accuracy and was selected as the final model.

---

# ⚙️ Hyperparameter Tuning

GridSearchCV (5-Fold Cross Validation)

### Best Parameters

```python
{
    "n_estimators": 200,
    "max_depth": None,
    "max_features": "sqrt",
    "min_samples_split": 2
}
```

**Best Cross Validation Accuracy**

```
98.13%
```

---

# 📈 Final Model Performance

| Metric | Score |
|---------|-------:|
| Accuracy | **98.24%** |
| Precision | **97.78%** |
| Recall | **99.44%** |
| F1 Score | **98.60%** |

---

# 📊 Confusion Matrix

| | Actual Approved | Actual Rejected |
|----------------------|----------------:|----------------:|
| Predicted Approved | 528 | 3 |
| Predicted Rejected | 12 | 311 |

Only **15 incorrect predictions out of 854 test samples**.

---

# ⭐ Feature Importance

| Rank | Feature | Importance |
|----:|----------------------------|----------:|
| 🥇 | CIBIL Score | **0.8088** |
| 🥈 | Loan Term | 0.0652 |
| 🥉 | Loan Amount | 0.0304 |
| 4 | Income | 0.0178 |
| 5 | Luxury Assets | 0.0175 |
| 6 | Commercial Assets | 0.0168 |
| 7 | Residential Assets | 0.0156 |
| 8 | Bank Assets | 0.0151 |
| 9 | Dependents | 0.0080 |
| 10 | Self Employed | 0.0027 |
| 11 | Education | 0.0021 |

**Observation:** The model relies heavily on **CIBIL Score**, making it the strongest predictor of loan approval.

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
- Streamlit *(Deployment)*

---

# 📁 Project Structure

```
Loan-Approval-Prediction/
│
├── data/
│   └── loan_approval_dataset.csv
│
├── notebooks/
│   └── loan_prediction.ipynb
│
├── models/
│   └── loan_approval_model.pkl
│
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

# 💡 Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering Concepts
- One-Hot Encoding
- ColumnTransformer
- Scikit-learn Pipeline
- Classification Algorithms
- Cross Validation
- Hyperparameter Tuning
- Model Evaluation
- Feature Importance Analysis
- Machine Learning Deployment

---

# 🚀 Future Improvements

- Build a Streamlit Web Application
- Deploy the model on Streamlit Community Cloud
- Experiment with XGBoost, LightGBM and CatBoost
- Add SHAP Explainability
- Perform Feature Engineering Experiments
- Create an interactive dashboard

---

# ▶️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Loan-Approval-Prediction.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
streamlit run app.py
```

---
