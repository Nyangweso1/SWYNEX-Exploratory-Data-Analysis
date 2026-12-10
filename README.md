# Telco Customer Churn: Exploratory Data Analysis

Task 2 of my internship with SWYNEX Technologies: exploring the cleaned dataset from Task 1 to find out which customers leave.

## Files
- `Telco_Churn_EDA.ipynb`: code, statistics, charts and insights
- `cleaned_telco_churn.csv`: cleaned dataset (7,043 rows, 21 columns)

## Tools
Python, pandas, Matplotlib, Google Colab

## How to run
1. Upload the notebook to [Google Colab](https://colab.research.google.com).
2. Choose **Runtime → Run all**.
3. Upload the CSV file when asked.

## Key insights
- 26.5% of customers churned.
- Month-to-month customers churn at 42.7%, compared with 2.8% on two-year contracts.
- 47.4% of customers in their first 12 months left.
- Fiber optic users churn at 41.9%, compared with 19.0% for DSL.
- Electronic check users churn at 45.3%.

## Anomalies
- No outliers in tenure or charges (IQR method).
- 11 customers have zero tenure and zero total charges.
- 69 customers have totals more than 20% away from tenure × monthly charge.

## Recommendations
- Offer incentives for longer contracts.
- Support new customers during their first year.
- Encourage automatic payments.

*These findings show associations, not proof of cause.*
