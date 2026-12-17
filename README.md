# Card spending analysis from a fictional bank dataset

<img width="1446" height="806" alt="dashboard" src="https://github.com/user-attachments/assets/898663a8-8cc0-4e46-a3a6-ec5f86944961" />

## What is it?
A fictional bank's database of customers, accounts and a year of card transactions. I wrote SQL queries in PostgreSQL to answer spending questions, then built a Power BI dashboard from the results.

## Questions answered
- How many card transactions were there, and how much was spent in total?
- How did card activity change month by month across the year?
- Which spending categories take the most money?

## Key findings
- 21,600 card transactions totalling £1.74M, an average of £80.74 per transaction.
- Activity rose through the year: July to December averaged about 12% more
  transactions per month than January to June. February was the quietest
  month (1,553 transactions).
- Travel is the biggest category by far: £634.2K, 36% of all card spending.
  Each of the other seven categories is about £158.5K (roughly 9% each).

## Tools
- PostgreSQL 
- Power BI Desktop 

## How it was made
The dataset is fictional. It was generated and does not describe any real bank or customer. 
The SQL queries, analysis and dashboard are my own work.

## Files
- `finance_setup.sql`: builds and fills the database in PostgreSQL
- `finance_dashboard.pbix`: the Power BI dashboard file
- `dashboard.png`: screenshot of the dashboard

## How to run it
1. Create a PostgreSQL database; `CREATE DATABASE analyst_project;`
2. Connect to it and run the script: `\i 'path/to/finance_setup.sql'`
3. Open `finance_dashboard.pbix` in Power BI Desktop and refresh the data.

Built by Jakub Urbanczyk.
