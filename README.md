# Banking Risk Analysis

A data analytics project focused on exploring banking customer data, analyzing financial relationships and building an interactive Power BI dashboard for financial reporting.

## Project Overview

This project analyzes banking customer information to understand customer demographics, income segments, loans, deposits, savings and other financial relationships.

It combines Python-based exploratory data analysis with Power BI visualizations to present key banking metrics and support data-driven financial analysis.

## Dataset

- **Customer Records:** 3,000
- **Customer Attributes:** 25
- **Data Format:** CSV and Excel
- **Additional Data:** Gender, Banking Relationship and Investment Advisor datasets.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Power BI
- DAX
- Microsoft Excel

## Project Workflow

1. **Data Exploration:** Examined the banking dataset structure, customer attributes and statistical summaries using Pandas and NumPy.
2. **Data Preprocessing:** Created income categories using `pd.cut()` and converted the Joined Bank field into a datetime format.
3. **Exploratory Data Analysis:** Analyzed financial distributions, customer attributes and correlations using Matplotlib and Seaborn.
4. **Financial Analysis:** Explored relationships involving bank loans, deposits, checking accounts, savings, credit card balances and business lending.
5. **Dashboard Development:** Developed an interactive Power BI dashboard to present customer, loan, deposit and financial performance metrics.

## Power BI Dashboard

The dashboard covers the following areas:

- **Home:** Overview of key banking metrics.
- **Loan Analysis:** Analysis of bank loans, business lending and customer income segments.
- **Deposit Analysis:** Analysis of bank deposits, savings, checking accounts and foreign currency accounts.
- **Summary Dashboard:** Consolidated financial KPIs and banking insights.

## DAX Measures

Implemented DAX functions and measures including:

- `SUM`
- `DISTINCTCOUNT`
- `SUMX`
- `SWITCH`
- `DATEDIFF`

These were used to calculate customer counts, total loans, deposits, processing fees and engagement metrics.

## Repository Structure

```text
banking-risk-analysis/
│
├── BankEDA (Version 1).ipynb
├── BankEDA (Version 2).ipynb
├── Banking.csv
├── datasets/
│   ├── gender.csv
│   ├── banking-clients.csv
│   ├── banking-relationships.csv
│   └── investment-advisors.csv
│
├── Banking Dashboard.pbix
└── README.md
```

## Project Objective

To demonstrate practical skills in banking data analysis, exploratory data analysis, financial KPI development and interactive dashboard reporting.

*This project is intended for educational and analytical purposes.*
