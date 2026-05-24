# Customer Churn Analysis and Prediction using Machine Learning

## Project Overview

This project focuses on analysing and predicting customer churn using machine learning techniques. Customer churn refers to customers discontinuing a company's services, which can impact business growth and customer retention.

The objective of this project is to analyse customer behaviour, identify churn-related patterns, and build predictive models that can support customer retention strategies.

---

## Dataset Information

- Dataset: Telco Customer Churn Dataset
- Source: Kaggle
- Records: 7032
- Target Variable: Churn

The dataset contains customer demographic details, service information, billing data, and churn status.

---

## Technology Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Project Workflow

Dataset Collection

↓

Data Cleaning and Preprocessing

↓

Exploratory Data Analysis (EDA)

↓

Feature Encoding

↓

Train-Test Split

↓

Model Building

↓

Model Evaluation

↓

Feature Importance Analysis

↓

Business Insights

---

## Machine Learning Models Used

### 1. Logistic Regression
Baseline classification model used for churn prediction.

### 2. Random Forest
Final model selected due to slightly better prediction performance.

---

## Model Performance

| Model | Accuracy |
|--------|----------|
| Logistic Regression | 78.5% |
| Random Forest | 79.2% |

---

## Screenshots

### Churn Distribution
![Churn Distribution](screenshots/churn_distribution.png)

### Contract vs Churn
![Contract vs Churn](screenshots/contract_vs_churn.png)

### Confusion Matrix
![Confusion Matrix](screenshots/confusion_matrix.png)

### Feature Importance
![Feature Importance](screenshots/feature_importance.png)

---

## Key Findings

- Month-to-month contracts showed higher churn tendency
- Customers with shorter tenure were more likely to churn
- Higher monthly charges were associated with increased churn tendency
- Contract type, tenure and billing variables were major churn drivers

---

## Project Structure

```text
Customer-Churn-Analysis-and-Prediction/
│
├── churn_prediction.ipynb
├── dataset.csv
├── README.md
├── requirements.txt
├── Customer_Churn_Report.pdf
├── screenshots/
```

---

## How to Run

1. Clone repository
2. Install required dependencies
3. Open Jupyter Notebook
4. Run `churn_prediction.ipynb`

```bash
pip install -r requirements.txt
```

---

## Conclusion

This project demonstrates the use of machine learning techniques for customer churn prediction and highlights the importance of customer retention strategies through data-driven analysis.

---

## References

1. Kaggle – Telco Customer Churn Dataset
2. Scikit-learn Documentation
3. Pandas Documentation
4. NumPy Documentation
5. Python Documentation