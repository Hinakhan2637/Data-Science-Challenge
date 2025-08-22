# 📊 Customer Churn Prediction  

## 🔎 Project Overview  
This project focuses on predicting **customer churn** for a subscription-based streaming service using **machine learning**. The aim is to identify customers who are most likely to leave the service, allowing the business to take proactive retention measures.  

The dataset includes customer demographics, subscription details, usage behavior, and support interactions.  

✅ Achieved an **AUC score of 75%**, ranking in the **top 1% (99th percentile)** of competition participants.  

---

## 🛠️ Technologies Used  
- **Python 3**  
- **Pandas, NumPy** – Data preprocessing & cleaning  
- **Matplotlib, Seaborn** – Data visualization  
- **Scikit-learn** – Machine learning models & evaluation  
- **XGBoost** – Gradient boosting model for high performance  

---

## 📂 Project Workflow  
1. **Data Preprocessing**  
   - Handled missing values (median for numeric, "Unknown" for categorical).  
   - Encoded categorical variables using Label Encoding / One-Hot Encoding.  
   - Scaled features where necessary.  

2. **Exploratory Data Analysis (EDA)**  
   - Distribution of churn vs. non-churn customers.  
   - Correlation between features and churn behavior.  
   - Visualized customer behavior (e.g., viewing hours, subscription type).  

3. **Modeling**  
   - **Logistic Regression** – baseline model.  
   - **Random Forest Classifier** – improved interpretability & feature importance.  
   - **XGBoost Classifier** – optimized predictive performance.  
   - Applied **cross-validation** and **hyperparameter tuning**.  

4. **Evaluation**  
   - Used **ROC-AUC score** as the main metric due to churn class imbalance.  
   - Best model achieved **0.75 AUC**.  

---

## 🚀 Results  
- Logistic Regression: **0.75 AUC**  
- Random Forest: strong interpretability with feature importance.  
- XGBoost: high predictive accuracy.  

🏆 Final model scored **75% AUC**, placing in the **top 1% of submissions**.  

---

## 📌 Key Learnings  
- The importance of **data cleaning & preprocessing** in ML pipelines.  
- Comparison of **simple vs. complex models** for churn prediction.  
- How feature engineering impacts model performance.  
- Why **ROC-AUC** is more reliable than accuracy in imbalanced classification tasks.  

---

## 📁 Repository Structure  
