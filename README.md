# 🧠 Customer Segmentation & Churn Prediction with Business Impact Analysis

## 📘 Project Overview
This project focuses on understanding customer behavior, predicting churn, and evaluating its **business impact** using **data-driven insights**.  
It integrates **machine learning models**, **customer segmentation (RFM Analysis)**, and **Power BI dashboards** to help businesses identify at-risk customers, understand loyalty drivers, and simulate the financial implications of churn mitigation strategies.

The complete workflow combines **data analysis**, **SQL-based feature engineering**, **machine learning modeling**, and **interactive Power BI visualization** — offering both technical depth and real-world business value.

---

## 🌍 Real-World Problem
In highly competitive industries such as **telecom, retail, and banking**, **customer retention** is often more cost-effective than acquiring new customers.  
However, many businesses struggle to:
- Identify customers who are likely to **churn (leave)**.
- Understand **why** customers churn.
- **Quantify** the potential **revenue loss** due to churn.
- Take **targeted actions** to reduce churn through data-backed strategies.

This project addresses these challenges by combining **predictive analytics** with **business impact simulation** to aid data-driven decision-making.

---

## 🎯 Objectives
1. **Predict Customer Churn** using multiple ML models (Logistic Regression, Random Forest, XGBoost).  
2. **Segment Customers** using RFM (Recency, Frequency, Monetary) analysis.  
3. **Visualize insights** through interactive Power BI dashboards:
   - Executive Summary  
   - Churn Prediction Explorer  
   - Model Insights  
   - Customer Segmentation (RFM)  
   - Business Impact Simulation (What-if Analysis)  
4. **Quantify the business impact** of churn and simulate revenue changes based on retention strategies.
5. Provide **actionable insights** for marketing and retention teams.

---

## 🧰 Tools & Technologies Used
| Category | Tools / Skills |
|-----------|----------------|
| **Languages** | Python, SQL |
| **Data Analysis** | Pandas, NumPy |
| **Machine Learning** | Scikit-learn, XGBoost |
| **Visualization** | Power BI, Matplotlib, Seaborn |
| **Database** | MySQL |
| **Model Evaluation** | ROC-AUC, Confusion Matrix, Precision-Recall |
| **Segmentation Analysis** | RFM (Recency, Frequency, Monetary) Model |
| **Business Simulation** | Power BI What-if Parameters |

---

## 🗂️ Dataset
- **Name:** Customer Behavior & Transactions Dataset (sample / synthetic / Kaggle-based)  
- **Records:** ~10,000 customers  
- **Features:**
  - Customer ID  
  - Gender, Age, Region  
  - Purchase Date, Last Purchase Date  
  - Total Transactions, Total Revenue  
  - Average Purchase Value  
  - Days Since Last Purchase  
  - Churn Flag (1 = churned, 0 = retained)

📊 **Data Sources:**  
- CSV dataset imported into SQL for data cleaning and feature extraction.  
- Transformed dataset exported to Power BI for visualization.

---

## 🧮 Key SQL Queries Implemented
Some important SQL queries used for feature engineering and analysis:

### 1. Total Customers
```sql
SELECT COUNT(*) AS total_customers FROM customers;

```

### 2. Average Revenue per Customer
```sql

SELECT ROUND(SUM(amount)/COUNT(DISTINCT cust_id),2) AS avg_revenue_per_customer
FROM transactions;
```

### 3. Repeat Purchase Rate
```sql

SELECT 
    ROUND(
        (COUNT(DISTINCT CASE WHEN txn_count > 1 THEN cust_id END) * 100.0) 
        / COUNT(DISTINCT cust_id),2
    ) AS repeat_purchase_rate
FROM (
    SELECT cust_id, COUNT(transaction_id) AS txn_count
    FROM transactions
    GROUP BY cust_id
) t;
```

### 4. Customer Tenure (in years)
```sql

SELECT cust_id, 
       TIMESTAMPDIFF(YEAR, signup_date, CURDATE()) AS tenure_years
FROM customers;
```

### 5. Top 5 Locations by Revenue
```sql

SELECT c.location, SUM(t.amount) AS total_revenue
FROM transactions t
JOIN customers c ON t.cust_id = c.cust_id
GROUP BY c.location
ORDER BY total_revenue DESC
LIMIT 5;
```

---

## ⚙️ Usage / How to Run

### 1. Data Preparation
- Import dataset into SQL.
- Execute all key SQL queries to generate RFM & churn-related features.
- Export the final dataset as CSV.

### 2. Model Training
In Python:
```bash
python churn_model.py
```
- Train Logistic Regression, Random Forest, and XGBoost models.
- Compare their performance (ROC-AUC, Precision, Recall, F1).
- Save best model as `churn_model.pkl`.

### 3. Visualization in Power BI
- Import the processed dataset.
- Create 5 pages of dashboards:
  1. Executive Summary  
  2. Churn Prediction Explorer  
  3. Model Insights  
  4. Customer Segmentation (RFM)  
  5. Business Impact Simulation (What-if Analysis)

### 4. What-If Simulation
Use Power BI’s “What-if Parameters” to:
- Simulate how reducing churn by X% impacts total revenue.
- Visualize ROI from retention strategies.

---

## 💡 Outcome / Insights
1. Identified **top churn drivers** (e.g., high recency, low frequency, low monetary value).  
2. Classified customers into **4 RFM segments** — “Champions”, “Loyal”, “At-Risk”, “Lost”.  
3. **XGBoost achieved the highest accuracy (~90%)** among models.  
4. Simulated **revenue impact** — showing that **reducing churn by 10% could increase revenue by ~₹X lakhs annually**.  
5. Provided a **prioritized action list** for retaining high-value customers.

---

## 📈 Power BI Dashboard Pages
| Page | Title | Description |
|------|--------|-------------|
| 1️⃣ | **Executive Summary** | KPIs like Active Customers, Churn %, Avg Monetary, Revenue Trend |
| 2️⃣ | **Churn Prediction Explorer** | Customer-level churn probabilities with filters |
| 3️⃣ | **Model Insights** | Feature importance, model comparisons, performance metrics |
| 4️⃣ | **Customer Segmentation (RFM)** | Visual representation of RFM segments |
| 5️⃣ | **Business Impact Simulation (What-if)** | Scenario-based revenue projections for churn reduction |

---

## 🧩 Project Architecture
```
Data Source → SQL Feature Engineering → Python ML Models → Power BI Dashboards → Business Decisions
```

---

## 🧠 Skills Demonstrated
- End-to-End Data Science Workflow
- SQL for Analytical Feature Creation
- Churn Prediction Modeling
- Customer Segmentation using RFM
- Power BI Dashboarding
- Business Impact Evaluation
- Machine Learning Model Evaluation
- Data Storytelling
 
---

## 🚀 Future Enhancements
- Incorporate **real-time churn alerts** via APIs.
- Deploy model as a **web app** using Flask or Streamlit.
- Automate **customer retention recommendation system** using AI.
- Integrate **time-based churn probability trend analysis**.

