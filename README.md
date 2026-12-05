# Telco-Customer-Churn-Analysis


## Project Overview

An end-to-end data analytics project focused on understanding customer churn in the telecommunications industry. The project explores customer behaviour, identifies key churn drivers, and analyses the potential revenue impact of customer attrition.

## Business Objectives

- Analyse overall customer churn and retention patterns.
- Identify customer segments with higher churn rates.
- Understand the relationship between tenure, contract type and churn.
- Examine the impact of additional services on customer retention.
- Identify opportunities to improve customer retention.

## Tools & Technologies

- **Python:** Data loading and preprocessing using Jupyter Notebook.
- **SQL:** Data querying and business analysis.
- **Excel:** Data inspection and validation.
- **Tableau:** Interactive dashboard and data visualisation.

## Dataset

The project uses the Telco Customer Churn dataset containing 7,043 customer records.

Source: Kaggle — IBM Telco Customer Churn Dataset.

## Key Insights

- Overall customer churn rate: **26.54%**.
- Estimated monthly revenue associated with churned customers: **approximately $139K**.
- Month-to-month contract customers showed a churn rate of **42.7%**, compared with **2.8%** for two-year contract customers.
- Customers in their first year had a churn rate of **47.4%**, compared with **14.0%** among customers with over two years of tenure.
- Customers without technical support had a churn rate of **41.6%**, compared with **15.2%** among those with technical support.
  
## Conclusion

The analysis highlights that customer churn is strongly associated with contract type, customer tenure and the availability of technical support.

Customers on month-to-month contracts and those in their first year of service demonstrate considerably higher churn rates. The findings suggest that improving early customer engagement, strengthening retention strategies and evaluating support services could help reduce customer attrition.

This project demonstrates how Python, SQL, Excel and Tableau can be used together to transform raw customer data into meaningful business insights.

## Interactive Tableau Dashboard

[View Telecom Customer Churn Dashboard on Tableau Public](https://public.tableau.com/app/profile/ayushi.tiwary/viz/TelcoCustomerChurnAnalysis_17945818990490/Dashboard1)

## Repository Contents

- `load_data.ipynb` — Python notebook for data loading and preprocessing.
- `queries.sql` — SQL queries for analysis.
- `telco.db` — Project database.
- `telco_customer_churn_day.csv` — Original dataset.
- `telco_clean.csv` — Cleaned dataset.

## Business Recommendations

- Improve retention strategies for month-to-month contract customers.
- Introduce targeted onboarding and engagement programmes for new customers.
- Evaluate technical support offerings as a potential retention lever.
- Identify high-risk customer segments for proactive intervention.

---

*This project was developed as part of my data analytics portfolio to explore customer behaviour and derive actionable business insights.*
