# Customer Churn Prediction

## 📌 Project Overview
This project focuses on predicting customer churn using machine learning techniques.
Customer churn refers to customers who discontinue a service.
The goal of this project is to identify customers who are likely to churn based on historical data.

---

## 📂 Dataset
- Dataset: Telco Customer Churn Dataset
- Source: Kaggle
- Total Records: ~7,000 customers
- Target Variable: Churn (Yes / No)

---

## 🛠️ Tech Stack
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 🔍 Project Workflow
1. Data loading and cleaning
2. Exploratory Data Analysis (EDA)
3. Feature engineering and encoding
4. Model building using Logistic Regression
5. Model evaluation using accuracy, classification report, and confusion matrix

---

## 📊 Exploratory Data Analysis (EDA)
Key insights from EDA:
- Customers with month-to-month contracts show higher churn.
- Higher monthly charges are associated with higher churn.
- Customers with low tenure are more likely to churn.

Sample visualizations:

![Churn by Contract](images/churn_contract.png)
![Churn by Monthly Charges](images/churn_monthlycharges.png)
![Correlation](images/correlation.png)

---

## 🤖 Model Used
- Logistic Regression

The model was chosen as a baseline classifier due to its simplicity and interpretability.

---

## 📈 Model Performance
- Evaluation Metrics:
  - Accuracy
  - Precision
  - Recall
  - Confusion Matrix

![Confusion Matrix](images/churn_confusionmatrix.png)

---

## 🧠 Conclusion
This project demonstrates an end-to-end data science pipeline for customer churn prediction.
Logistic Regression provided reliable baseline performance and helped identify important factors
contributing to customer churn.

---

## 🚀 Future Improvements
- Try advanced models such as SVM, Random Forest, and XGBoost
- Perform hyperparameter tuning
- Deploy the model using Streamlit

---

## 📬 Author
**Vansh Mishra**  
Aspiring Data Scientist
