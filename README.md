# 🏦 Bank Loan Risk Analysis | SQL, Power BI, DAX

An end-to-end analysis of **38,576 loan applications** using **PostgreSQL** and **Power BI** to monitor portfolio health and credit risk: data validation, bad-loan analysis across grade, term, purpose and verification status, and a two-page interactive dashboard.

![Overview Dashboard](Bank%20Loan%20Analytics%20Dashboard%20Overview%20Preview.png)
![Summary Dashboard](Bank%20Loan%20Analytics%20Dashboard%20Summary%20Preview.png)

## 🎯 Business Problem

A lending team needs to monitor portfolio health and identify where credit risk is concentrated:

- How many loans were funded, for how much, and how much has been received?
- What share of loans are good, bad (charged off) or current?
- How does the bad-loan rate change by grade, loan term, purpose and verification status?
- Where is lending concentrated by state and over time?

## 📊 Dataset

| Item | Detail |
|---|---|
| Records | 38,576 loan applications |
| Columns | 23 |
| Fields used | Loan amount, total payment, loan status, grade, sub-grade, term, purpose, interest rate, DTI, home ownership, verification status, state, annual income, employment length, issue date |

**Definitions:** Bad loan = Charged Off. Good loan = Fully Paid or Current.

## 🔧 Workflow

**1. SQL — Part 1: Exploratory analysis**
- Record and column checks, duplicate loan and member IDs, missing values
- Loan amount, income, interest rate and DTI statistics
- Distribution of loan status, purpose, grade, home ownership, verification, term and state

**2. SQL — Part 2: 15 business questions**
- Total applications, funded amount and payments
- Charged-off loans and amounts by grade and state
- Average interest rate and DTI by grade
- Monthly application and funding trends
- Good vs. bad loan share, and bad-loan rate by grade, purpose, term and verification status

SQL techniques used: `SELECT`, `WHERE`, `GROUP BY`, `ORDER BY`, `CASE`, aggregate functions, subqueries and date functions.

**3. Power BI — two-page dashboard**
- **Summary page:** KPI cards, good vs. bad loan split, and breakdowns by loan status
- **Overview page:** monthly trend, state map, loan term, purpose treemap and grade analysis, with Purpose and Grade slicers, a reset button and page navigation
- **DAX measures:** Total Loan Application, Total Funded Amount, Total Amount Received, Average Interest Rate, Average DTI Ratio, Good Loan %, Bad Loan %

## 🔎 Key Findings

| Metric | Result |
|---|---|
| Loan applications | 38,576 |
| Total funded amount | 435.76M |
| Total payment received | 473.07M |
| Average interest rate | 12.05% |
| Average DTI | 13.33% |
| Good loans | 86.18% |
| Bad loans (charged off) | 13.82% |
| Bad-loan rate by grade | Rises from 5.70% (Grade A) to 31.31% (Grade G) |
| Bad-loan rate by term | 22.34% for 60-month loans vs. 10.71% for 36-month loans |

> Amounts are shown as in the dataset, which does not specify a currency. Total payment minus funded amount is not profit, because the data does not include costs, recoveries or losses.

## 💡 Recommendations

- Monitor bad-loan rate together with funded amount, so high-risk and high-exposure segments get attention first.
- Track grade and term as primary risk dimensions: risk rises sharply for lower grades and 60-month loans.
- Add monthly risk monitoring (applications, funded amount, bad-loan rate) to the dashboard.

## 📂 Repository Contents

- `financial_loan.csv` and `financial_loan.xlsx` — dataset
- Two SQL scripts — Part 1 (EDA) and Part 2 (business questions)
- `Bank Loan Analytics Dashboard Power BI.pbix` — dashboard
- Dashboard preview images (Summary and Overview)
- `Bank_Loan_Analytics_Project_Report.pdf` and `Problem Statement.pptx` — report and problem statement

## 👤 Author

**Sujal Mondal** — Aspiring Data Analyst
GitHub: [CodeWithSujal28](https://github.com/CodeWithSujal28) · LinkedIn: [Sujal Mondal](https://www.linkedin.com/in/sujal-mondal/)
