# Customer Segmentation & Churn Prediction Project

This project analyzes customer churn risk by segmenting customers into distinct clusters and developing targeted retention strategies. It also applies machine learning models — including a high-performing deep neural network — to accurately predict churn.

---

## 📌 Project Objectives

- Segment customers into clusters based on churn risk.
- Identify key features driving churn (e.g., contract type, payment method).
- Train ML models to predict churn accurately.
- Provide actionable strategies for retention per customer cluster.

---

## 📊 Data Analysis & Segmentation

- **Exploration:** Cleaned and normalized data; key features include tenure, contract type, monthly charges, and payment method.
- **Segmentation:** Clustering resulted in 3 risk categories:
  - **Cluster 0 (High Risk):** 40.8% churn rate
  - **Cluster 1 (Moderate Risk):** 17.7% churn rate
  - **Cluster 2 (Low Risk):** 1.7% churn rate

---

## 🧠 Machine Learning Models

Models used for churn classification:
- Logistic Regression
- Decision Tree
- Random Forest
- **Deep Neural Network** (best-performing model)

**Top Model Performance (DNN):**
- Accuracy: 97%
- Precision: 97%
- Recall: 96%
- F1-score: 97%

---

## 🔍 Cluster-Wise Summary

### Cluster 0: High Risk (40.8% churn)
- Mostly short-term, low-tenure, electronic check users.
- Strategy: Contract renewal incentives, automatic payment rewards, service add-ons.

### Cluster 1: Moderate Risk (17.7% churn)
- More stable users, some service adoption.
- Strategy: Loyalty programs, family bundles, upselling.

### Cluster 2: Low Risk (1.7% churn)
- High-tenure, long contracts, low check usage.
- Strategy: Retention focus, referral incentives, customer feedback.

---

## 💡 Strategic Insights

- Longer contracts and auto-payments reduce churn.
- Electronic check users and low-tenure customers are high-risk.
- Personalized offers and loyalty perks can help mitigate churn in risky clusters.

---

## 📁 Files

- `customer_segmentation_churn.ipynb`: Full analysis and modeling workflow.
- `README.md`: Project summary and strategic overview.

---

## 🧾 Conclusion

Tailoring retention strategies by customer risk cluster can significantly improve satisfaction and reduce churn. Combining clustering with predictive ML enables both proactive and personalized customer engagement.
