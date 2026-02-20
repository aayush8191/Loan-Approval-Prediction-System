# 🏦 Loan Approval Prediction

A machine learning project that predicts whether a loan application will be approved based on applicant financial and personal information. The model aims to help financial institutions prioritize and streamline the loan approval process, improving decision-making accuracy and customer service efficiency.

## 📌 Project Objective

To analyze and predict loan approval outcomes using applicant features like income, employment status, CIBIL score, and asset distribution. This system helps banks:
- Identify eligible applicants faster
- Optimize resource allocation
- Minimize credit risk using predictive insights

---

## 🗂️ Dataset Overview

The dataset contains 4269 records with 13 features, including:

| Feature                    | Description                              |
|---------------------------|------------------------------------------|
| `loan_id`                 | Unique ID of the loan                    |
| `no_of_dependents`        | Number of dependents                     |
| `education`               | Applicant’s education level              |
| `self_employed`           | Employment status                        |
| `income_annum`            | Annual income                            |
| `loan_amount`             | Requested loan amount                    |
| `loan_term`               | Loan duration in years                   |
| `cibil_score`             | CIBIL score (300–900 scale)              |
| `residential_asset_value` | Value of residential assets              |
| `commercial_asset_value`  | Value of commercial assets               |
| `luxury_asset_value`      | Value of luxury assets                   |
| `bank_assets_value`       | Value of bank assets                     |
| `loan_status`             | Approval status (Approved/Rejected)      |

---

## 🧹 Data Preprocessing

- Removed non-contributory features (`loan_id`)
- Combined asset features into `Movable_assets` and `Immovable_assets`
- Label encoded categorical variables
- Checked and confirmed absence of null values

---

## 📊 Exploratory Data Analysis (EDA)

Key insights:
- **CIBIL score** is the most influential factor in loan approval.
- Applicants with **higher income and more assets** are more likely to be approved.
- **Number of dependents** inversely affects approval chances.
- **Education level** has negligible impact on approval likelihood.

Visualizations included:
- Distribution plots for income, CIBIL score, and assets
- Violin and box plots for feature-target comparisons
- Correlation heatmaps

---

## 🤖 Machine Learning Models

### 1. Decision Tree Classifier
- Accuracy: **91.4%**
- F1-Score: 0.98
- Better overlap with actual labels in distribution plots

### 2. Random Forest Classifier
- Accuracy: **89.4%**
- F1-Score: 0.98
- Slightly higher variance and false positives

---

## 📈 Model Evaluation

Evaluation metrics used:
- Confusion Matrix
- Precision, Recall, F1-Score
- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)

The Decision Tree model achieved:
- R² Score: 0.9148
- MAE: 0.0199

The Random Forest model achieved:
- R² Score: 0.8947
- MAE: 0.0245

---
## 📊 Results & Model Performance

<p float="left">
  <img src="Load_status_by_Education.png" width="300"/>
  <img src="number_of_dependents.png" width="310"/>
  <img src="output_cibil_score.png" width="345"/>
</p>
<p float="left">
  <img src="Loan_term.png" width="300"/>
  <img src="output_loan_amount_vs_load_term.png" width="310"/>
  
</p>

---

## 🏁 Conclusion

✅ **Best Model**: Decision Tree Classifier  
📌 **Key Predictive Factors**:
- CIBIL Score
- Movable & Immovable Assets
- Annual Income
- Loan Term & Amount

This project shows how machine learning can assist banks in automating and optimizing the loan approval process with high accuracy.

---

## 💡 Future Work

- Hyperparameter tuning
- Add cross-validation for robustness
- Deploy as a Flask/Streamlit web app for real-time prediction

---

## 🛠️ Tech Stack

- **Language**: Python  
- **Libraries**: `Pandas`, `NumPy`, `Matplotlib`, `Seaborn`, `Scikit-learn`  
- **Models**: Decision Tree, Random Forest  
- **Environment**: Jupyter Notebook

---

## 👨‍💻 Author

**Aashutosh Yadav**  
National Institute of Technology, Bhopal  
*Data Science Enthusiast | ML Developer | Analytics Explorer*
