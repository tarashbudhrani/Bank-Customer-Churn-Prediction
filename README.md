# 🏦 Bank Customer Churn Prediction

Predicting whether a bank customer will leave using machine learning — built with Python, Scikit-learn, and Pandas on a 10,000-record dataset.

---

## 📌 Project Overview

Customer churn directly impacts a bank's revenue. This project analyzes customer demographics and financial behavior to predict churn risk — enabling proactive retention strategies before high-value customers leave.

**Result:** Achieved **86.9% prediction accuracy** using a tuned Random Forest classifier.

---

## 📂 Dataset

- **Source:** [Kaggle — Churn for Bank Customers](https://www.kaggle.com/datasets/mathchi/churn-for-bank-customers)
- **Size:** 10,000 rows × 14 columns
- **Target:** `Exited` (1 = churned, 0 = retained)

| Feature | Description |
|---|---|
| `CreditScore` | Customer credit score |
| `Geography` | Country (France, Germany, Spain) |
| `Age` | Customer age |
| `Tenure` | Years with the bank |
| `Balance` | Bank account balance |
| `NumOfProducts` | Number of bank products used |
| `HasCrCard` | Holds a credit card (1/0) |
| `IsActiveMember` | Active bank member (1/0) |
| `EstimatedSalary` | Annual salary estimate (USD) |

---

## 🔍 Key Findings from EDA

| Factor | Insight |
|---|---|
| **Age** | Customers aged 40–50 had the highest churn rate |
| **Geography** | German customers churned at nearly 2x the rate of French/Spanish customers |
| **Active Status** | Inactive members were significantly more likely to churn |
| **Products** | Customers with 3–4 products had disproportionately high churn |
| **Balance** | Customers with zero balance and those with balance 100K–150K were most likely to leave |
| **Credit Score** | Not a strong churn predictor — similar distribution across churned/retained |
| **Salary** | No clear pattern — weak predictor of churn |

---

## ⚙️ Methodology

```
Raw Data → Cleaning → EDA → Preprocessing → Model Training → Evaluation
```

**1. Data Cleaning**
- Dropped non-predictive columns: `RowNumber`, `CustomerId`, `Surname`
- Verified zero null values and zero duplicates

**2. Preprocessing**
- Label Encoding: `Geography`, `Gender`
- Standard Scaling: `CreditScore`, `Balance`, `EstimatedSalary`
- Train-Test Split: 70% train / 30% test

**3. Models**
- Decision Tree Classifier — tuned via GridSearchCV
- Random Forest Classifier — tuned via GridSearchCV

**GridSearchCV Parameters Tuned:**

| Parameter | Values Tested |
|---|---|
| `max_depth` | 2, 4, 6, 8, 10 |
| `min_samples_leaf` | 2, 4, 6, 8, 10 |
| `criterion` | gini, entropy |

---

## 📊 Results

| Model | Accuracy |
|---|---|
| Decision Tree | 86.1% |
| **Random Forest** | **86.9%** |

Best Random Forest params: `max_depth=10`, `min_samples_leaf=8`, `criterion=entropy`

---

## 🛠️ Tech Stack

| Tool | Usage |
|---|---|
| Python | Core language |
| Pandas | Data manipulation & cleaning |
| Scikit-learn | Model building, GridSearchCV, evaluation |
| Seaborn / Matplotlib | EDA visualizations |

---

## 🚀 How to Run

```bash
# Clone the repo
git clone https://github.com/tarashbudhrani/Bank-Customer-Churn-Prediction.git
cd Bank-Customer-Churn-Prediction

# Install dependencies
pip install pandas scikit-learn seaborn matplotlib

# Run the notebook
jupyter notebook Bank_Customer_Churn_Prediction.ipynb
```

---

## 📁 Repository Structure

```
├── Bank_Customer_Churn_Prediction.ipynb   # Main notebook
├── churn.csv                              # Dataset
└── README.md                              # Project documentation
```

---

## 👤 Author

**Tarash Budhrani**  
[LinkedIn](https://linkedin.com/in/tarash-budhrani) • [GitHub](https://github.com/tarashbudhrani)
