# Customer Churn Analysis & Exploration

## 1. Project Overview

Customer churn refers to the situation in which customers discontinue a company's products or services.

The objective of this project is to perform Exploratory Data Analysis (EDA) on a telecommunications customer dataset to identify patterns and factors associated with customer attrition.

The analysis focuses on customer demographics, tenure, monthly charges, contract types, and other service-related characteristics.

## 2. Dataset Information

- **Dataset:** IBM Telco Customer Churn
- **Total records:** 7,043
- **Total columns:** 21
- **Target variable:** Churn
- **Data types:** Numerical and categorical

The dataset contains customer information, subscribed services, billing details, contract information, and churn status.

## 3. Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 4. Data Cleaning and Preprocessing

The following preprocessing steps were performed:

1. Loaded the telecommunications customer dataset using Pandas.
2. Inspected the dataset dimensions, data types, and initial records.
3. Identified 11 blank values in the `TotalCharges` column.
4. Converted `TotalCharges` from object to numeric format.
5. Replaced the 11 missing values with 0 because the affected customers had zero tenure.
6. Verified that no missing values remained.
7. Checked for duplicate customer IDs; no duplicates were found.

The cleaned dataset contains 7,043 records and 21 columns.

## 5. Exploratory Data Analysis

The following analyses were performed:

### 5.1 Customer Churn Distribution

The dataset contains:

- Customers retained: 5,174 (73.46%)
- Customers churned: 1,869 (26.54%)

![Customer Churn Distribution](images/churn_distribution.png)

![Customer Churn Percentage](images/churn_percentage.png)

**Business Insight:** Approximately 26.54% of customers discontinued the company's services. This indicates an opportunity to improve customer retention.

### 5.2 Customer Tenure vs Churn

| Metric | Retained | Churned |
|---|---:|---:|
| Mean tenure | 37.57 months | 17.98 months |
| Median tenure | 38 months | 10 months |

![Tenure vs Churn](images/tenure_vs_churn.png)

**Business Insight:** Customers who churned generally had shorter relationships with the company. Early customer engagement and onboarding may help improve retention.

### 5.3 Monthly Charges vs Churn

| Metric | Retained | Churned |
|---|---:|---:|
| Mean monthly charges | $61.27 | $74.44 |
| Median monthly charges | $64.43 | $79.65 |

![Monthly Charges vs Churn](images/monthly_charges_vs_churn.png)

**Business Insight:** Churned customers had higher average monthly charges than retained customers. Pricing and perceived service value may be important areas for further investigation.

### 5.4 Contract Type vs Churn

Contract types were compared to investigate how customer churn rates differ across month-to-month, one-year, and two-year contracts.

![Contract-wise Churn](images/contract_wise_churn.png)

**Business Insight:** Contract type is an important customer segmentation variable to investigate when developing retention strategies.

### 5.5 Correlation Analysis

A numerical correlation heatmap was generated to examine relationships between numerical customer features and the encoded churn variable.

![Correlation Heatmap](images/correlation_heatmap.png)

**Business Insight:** Correlation analysis helps identify numerical relationships that may be relevant to customer attrition. Correlation does not establish causation.

## 6. Key Business Recommendations

Based on the exploratory findings:

1. Improve onboarding and engagement for newly acquired customers.
2. Investigate pricing concerns among customers with higher monthly charges.
3. Examine contract preferences and churn patterns across customer segments.
4. Develop targeted customer-retention strategies.
5. Monitor customer tenure and billing patterns to identify potential retention risks.

## 7. Project Deliverables

- Executed Jupyter Notebook: `Customer_Churn_EDA.ipynb`
- High-resolution visualization images in the `images/` directory.
- Project documentation: `README.md`

## 8. Conclusion

This project explores customer churn patterns in a telecommunications dataset using Python and exploratory data analysis.

The findings show meaningful differences in customer tenure and monthly charges between retained and churned customers.

These insights can help businesses investigate customer attrition and develop data-driven customer-retention strategies.

## 9. Project Structure

```text
Task-1-Customer-Churn-Analysis/
│
├── Customer_Churn_EDA.ipynb
├── README.md
│
└── images/
    ├── churn_distribution.png
    ├── churn_percentage.png
    ├── tenure_vs_churn.png
    ├── monthly_charges_vs_churn.png
    ├── contract_wise_churn.png
    └── correlation_heatmap.png
```

## 10. Internship Information

**Program:** CodeNova AI/ML Internship  
**Batch:** 02  
**Project:** Task 1 — Customer Churn Analysis & Exploration
