# 📊 Telecom Customer Churn – Data Preparation & Exploratory Data Analysis

A data analytics project focused on preparing and analyzing telecom customer data to identify churn patterns, understand customer behavior, and uncover factors associated with customer retention using Python.

## 📌 Project Overview

This project analyzes the Telecom Customer Churn dataset to understand why customers leave a telecom service. It involves data cleaning, missing value treatment, feature engineering, exploratory data analysis (EDA), and data visualization.

The objective is to identify patterns in customer churn and generate meaningful business insights that can support customer retention strategies.

## 🎯 Project Objectives

- Clean and preprocess the telecom customer dataset.
- Handle missing values and incorrect data types.
- Create meaningful features such as tenure groups and average monthly spend.
- Encode categorical variables for analysis.
- Explore customer churn patterns.
- Identify key factors associated with customer retention and churn.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
- **Development Environment:** Google Colab / Jupyter Notebook
- **Dataset:** IBM Telco Customer Churn Dataset

## 📂 Dataset

**Telco Customer Churn Dataset**

The dataset contains 7,043 customer records and 21 original columns.

Important attributes include:

- CustomerID
- Gender
- SeniorCitizen
- Partner
- Dependents
- Tenure
- PhoneService
- InternetService
- Contract
- MonthlyCharges
- TotalCharges
- PaymentMethod
- Churn

## ⚙️ Data Cleaning & Preparation

The following preprocessing steps were performed:

1. Checked and handled missing and blank values.
2. Removed unnecessary whitespace from categorical values.
3. Converted `TotalCharges` into numeric format.
4. Handled invalid or missing numerical values.
5. Created tenure groups to categorize customer subscription duration.
6. Created an `AvgMonthlySpend` feature.
7. Encoded Yes/No categorical values into binary format.
8. Applied one-hot encoding to multi-category variables for model-ready data.

## 📊 Exploratory Data Analysis

The analysis includes visualizations to understand:

1. **Churn Distribution:** Comparison of churned and retained customers.
2. **Contract Analysis:** Churn rates across different contract types.
3. **Tenure Analysis:** Relationship between customer tenure and churn.
4. **Monthly Charges Analysis:** Comparison of monthly charges for churned and retained customers.
5. **Payment Method Analysis:** Churn patterns across payment methods.
6. **Customer Segmentation:** Exploration of customer characteristics and service usage.

## 🔍 Key Insights

- Overall customer churn rate is approximately **26.5%**.
- Month-to-month contract customers have a higher churn rate of approximately **42.7%**.
- Two-year contract customers have a much lower churn rate of approximately **2.8%**.
- Customers who churned had an average tenure of approximately **18 months**, compared with approximately **37.6 months** for retained customers.
- Churned customers had higher average monthly charges (approximately **$74.44**) than retained customers (approximately **$61.27**).
- Electronic check users had the highest churn rate among payment methods, at approximately **45.3%**.

*These findings represent observed associations in the dataset and do not establish causation.*

## 💻 How to Run the Project

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Customer-Churn-EDA
```

### 2. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 3. Run the Notebook

Open `customer_churn_data_preparation_eda.ipynb` in Jupyter Notebook or Google Colab and execute the cells.

## 📁 Project Structure

```text
Customer-Churn-EDA/
│
├── customer_churn_data_preparation_eda.ipynb
├── telecom_churn_cleaned.csv
├── customer_churn_top_5_insights.md
│
├── visuals/
│   ├── outputs_CustomerChurn.pdf
│
└── README.md
```

## 🚀 Conclusion

This project demonstrates an end-to-end data preparation and exploratory analysis workflow. It highlights important customer churn patterns and provides data-driven insights that can help businesses understand customer retention challenges.

## 👩‍💻 Author

**Sudeshna Chakraborty**

GitHub: https://github.com/sudeshna52

---

⭐ If you find this project useful, feel free to explore the repository!

**Dataset Credit:** IBM Telco Customer Churn Dataset, commonly distributed through Kaggle.
