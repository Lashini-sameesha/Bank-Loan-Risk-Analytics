# Bank Loan Risk Analytics | Power BI Dashboard

> **Note:** This project uses **sample (synthetic) data**. It does not contain any real customer information.

## Project Overview

An interactive 4-page Power BI dashboard that analyses loan performance and risk for a bank across branches, loan types and years.

## Dashboard Pages

| Page | What it shows |
|---|---|
| **Overview** | Headline KPIs, loan amount by branch, monthly trend by year, overdue rate by risk rating, loan status split |
| **Risk Analysis** | Overdue rate by loan size, income band, loan type and year, plus a Branch x Risk Rating heat table |
| **Branch Performance** | Branch comparison: loan amount, overdue %, high risk loans, estimated annual interest, average loan amount |
| **Loan Type & Interest** | Interest rate by loan type, interest trend, estimated annual interest share, loan type scorecard |

All pages share **Year, Branch and Loan Type slicers** that stay in sync across the report, and a left-side navigation panel.

## Key Numbers

- **977** total loans, **2.69 Bn** total loan amount
- **9.59%** average interest rate
- **26.9%** overdue rate, **32.0%** high risk share
- **243.52 M** estimated annual interest

## Key Insights

- **Galle** has the highest total loan amount.
- **Kandy** has the highest overdue rate.
- **Home** loans make up the largest share of the loan book.
- **Personal** loans carry the highest average interest rate.


## Tools Used

- Power BI Desktop
- DAX measures (Total Loans, Overdue Rate %, High Risk %, Avg Interest Rate, Estimated Annual Interest)
- Data modelling with a date table

## Design Choices

- Dark navy theme with a consistent colour system
- Meaningful colours: red = high risk / overdue, green = low risk / paid, grey = unknown
- Page navigation sidebar, synced slicers and conditional formatting

## Author

**Lashini Sameesha**  
B.Sc. (Physical Science) graduate, Statistics and Mathematics, University of Sri Jayewardenepura.  
Interested in Business Intelligence and Data Analytics.
