# Mobile-Money Fraud Analysis Using PostgreSQL and Power BI

> Fraud type, time, amount, receiver, balance and rule analytics on 6.3 million+ mobile-money transactions

**Tools:**  SQL · PostgreSQL · Power BI · DAX · Dashboard · GitHub &nbsp;|&nbsp; **Dataset:** PaySim &nbsp;|&nbsp; **Status:** Completed


# Project Overview

This project analyzes 6,362,620 simulated mobile-money transactions to find **where, when and how fraud happens**, to check whether the current fraud alert works, and to compare simple detection rules.

The data is checked and summarized in **PostgreSQL**, and the results are shown in a **10-page Power BI dashboard**.

**Why I built it:** to practice a complete analytics workflow, from raw data to business recommendations, on a problem a real fraud team faces. The main business problem:

- Fraud is hard to see: it is not clear which products, hours, amounts and accounts carry the most risk.
- The current alert is almost silent: it fired on only 16 transactions.
- There is no evidence for new rules: the trade-off between catching fraud and stopping honest customers is not visible.

# Objectives

The project answers one main question:

> **Where is fraud concentrated, and which simple rules should be added to catch more of it at an acceptable cost?**

To answer it, the project aims to:

1. Show how big the fraud problem is, in transactions and in money.
2. Find where fraud concentrates: transaction type, hour, day, amount and receiver.
3. Check how well the current alert works.
4. Compare candidate rules on how much fraud they catch and how many honest transactions they stop.
5. Deliver a 10-page dashboard built on validated SQL views.

# Dataset

| Item | Detail |
|---|---|
| **Name** | Synthetic Financial Datasets For Fraud Detection (PaySim) |
| **Source** | Kaggle, [`ealaxi/paysim1`](https://www.kaggle.com/datasets/ealaxi/paysim1) |
| **Size** | 6,362,620 rows and 11 columns (about 494 MB) |
| **Period** | 743 hours, about 30 days |
| **Fraud** | 8,213 transactions (0.129%) |

**Important columns**

| Column (clean name) | Meaning |
|---|---|
| `time_step` | Hour number, 1 step = 1 hour |
| `transaction_type` | PAYMENT, TRANSFER, CASH_OUT, CASH_IN or DEBIT |
| `amount` | Money moved |
| `sender_id`, `receiver_id` | Sender (C) and receiver (C = customer, M = merchant) |
| `sender_balance_before`, `sender_balance_after` | Sender balance before and after |
| `receiver_balance_before`, `receiver_balance_after` | Receiver balance before and after |
| `is_fraud` | 1 = fraud (the target) |
| `is_flagged_fraud` | 1 = the system's own alert fired |

**Data sharing:** the full file is not stored here because it is large. Download it from Kaggle (see [`data/README.md`](data/README.md)). The repository only has a small 1,000-row sample for preview. Please check the dataset on Kaggle.

**Limitations of the data:** it is simulated, has no customer history, no transaction ID and no currency, and fraud transactions are cancelled, so balance columns can leak the answer.

# Tools and Technologies

| Area | Tools |
|---|---|
| Database | PostgreSQL, pgAdmin |
| Analysis | SQL (CTEs, CASE, GROUP BY, HAVING, UNION ALL, CROSS JOIN, subqueries, views) |
| Dashboard | Power BI Desktop, DAX measures |
| Documentations | GitHub 

# Methodology

```
CSV file -> transactions table -> quality checks -> 5 summary views -> DAX -> Power BI dashboard -> findings and recommendations
```

1. **Data setup.** Created a table with clean column names and imported the CSV.

2. **Data cleaning and quality checks.** Checked missing values, duplicates, valid values, time range, negative amounts and balances. The data was clean, so nothing was deleted. The 16 zero-amount rows were kept and documented.

3. **SQL analysis.** Explored the data and answered each business question with SQL.

4. **Summary views.** Built 5 views that shrink 6.3 million rows into small tables, and checked that each one adds up to the raw table.

5. **Dashboard development.** Loaded only the 5 views into Power BI, created all DAX measures, and built 10 pages (one business question per page, with no relationships between the views).

6. **Validation.** Compared the numbers of every page with the SQL results.

7. **Rule simulation.** Tested 5 detection rules on flagged, caught, precision and recall.

Rates are always **total frauds divided by total transactions**, never an average of rates.

# Key Findings

| # | Finding | Evidence |
|---|---|---|
| 1 | Fraud is small in count but large in money | 0.13% of transactions (8,213 of 6,362,620) but 1.05% of the money (12.06bn) |
| 2 | Only two transaction types are attacked | TRANSFER 4,097 frauds (0.769%) and CASH_OUT 4,116 (0.184%). PAYMENT, CASH_IN and DEBIT have none |
| 3 | Night is the riskiest time | Fraud rate is 22.08% at 3 AM and 22.30% at 4 AM. Hours 0 to 5 hold 2,054 frauds (25%) |
| 4 | Risk rises with the amount | Rate rises from 0.022% (up to 10K) to 2.111% (1M to 10M). No fraud above 10M |
| 5 | Fraud is steady and spread out | About 265 frauds a day (216 to 320), over 8,169 receivers (only 44 received two) |
| 6 | The current alert catches almost nothing | 16 of 8,213 frauds (0.19%), and no CASH_OUT fraud |
| 7 | No single rule is enough | Night rule: 19.10% precision and 25.01% recall. Above 500K: 47.05% recall. |

# Recommendations

1. Replace or widen the current alert, and keep it as a high-confidence rule.
2. Focus controls on TRANSFER and CASH_OUT, with the strictest checks on TRANSFER.
3. Add a night rule (0 to 5 AM) and a large-amount rule (above 500K, or 1M if review capacity is limited), and combine them in tiers.
4. Track money lost as a main KPI, watch the daily fraud count, and track precision and recall every month.
5. Do not build the plan around blocking receiver accounts. Fraud is spread over thousands of them.

# Dashboard Screenshots

Every page answers one business question. All numbers were compared with SQL results.

### Page 1: Executive Summary
![Page 1: Executive Summary](https://github.com/hereissoumenbiswas/paysim_fraud_analysis_postgresql_powerbi/blob/main/dashboard_screenshots/01_Executive_Summary.png)
*Fraud is 0.13% of transactions but 1.05% of the money.*

### Page 2: Business Landscape
![Page 2: Business Landscape](https://github.com/hereissoumenbiswas/paysim_fraud_analysis_postgresql_powerbi/blob/main/dashboard_screenshots/02_Business_Landscape.png)
*TRANSFER is 8% of transactions but moves 42% of all money.*

### Page 9: Alert Performance
![Page 9: Alert Performance](https://github.com/hereissoumenbiswas/paysim_fraud_analysis_postgresql_powerbi/blob/main/dashboard_screenshots/09_Alert_Performance.png)
*The current alert caught 0.19% of fraud.*

# How to Use or Reproduce the Project

**Software needed:** PostgreSQL with pgAdmin, and Power BI Desktop (install the Npgsql provider if Power BI asks for it).

## **Steps**

1. Download the dataset from Kaggle (see [`data/README.md`](data/README.md)).
2. Create a database in PostgreSQL, for example `fraud_analysis`.
3. Run the scripts in [`sql/`](sql/) in order, from `01` to `07`. In `01_database_setup.sql`, change the CSV path to your own.
4. Check the expected numbers: 6,362,620 rows, 8,213 frauds, 16 flagged. The views have 7,949, 2, 8,169, 7 and 5 rows.
5. Open `powerbi/mobile_money_fraud_analysis.pbix` in Power BI Desktop.
6. Go to **Home → Transform data → Data source settings**, change the server and database to yours, and click **Refresh**.

## **SQL scripts**

| File | What it does |
|---|---|
| `01_database_setup.sql` | Creates the table and imports the CSV |
| `02_dataset_exploration_and_quality_check.sql` | Explores the data and runs the quality checks |
| `03_vw_fraud_summary.sql` | Main summary view by type, hour, day and amount band |
| `04_vw_receiver_type_summary.sql` | Splits transactions by receiver type |
| `05_vw_fraud_receivers.sql` | Receiver accounts that received fraud |
| `06_vw_balance_patterns.sql` | Balance patterns on sender and receiver accounts |
| `07_vw_rule_simulation.sql` | Tests the detection rules |
| `08_BRD2.sql` | Some business questions solved |

## **Repository structure**

```text
mobile-money-fraud-analysis-sql-powerbi
├── README.md
├── BRD                            Business Requirements Document
├── data                           sample data and dataset notes
├── sql_scripts                    7 SQL scripts, in the order to run them
├── complete_project               Power BI dashboard file (.pbix)
├── dashboard_screenshots          screenshots of the 10 dashboard pages
├── documentations                 SQL documentation
├── findings_and_recommendations   findings, evidence and insights for each page
└── project_report                 final project report
```

# Limitations and Assumptions

- **The data is simulated.** Patterns are cleaner than in real life, so the results show the method, not real bank performance.

- **Balance columns may leak the answer.** Fraud transactions are cancelled in this dataset, so the balance patterns (Page 8) are not safe to use as rules. The main rules use only amount, type and time.

- **Rules were tested on the same data they were designed from.** No separate test data was used, so real performance would probably be lower.

- **Traffic is very uneven across days.** Daily rates spike on quiet days, and day 31 is 100% fraud only because no honest transactions exist after hour 718.

- **No customer history, no transaction ID and no currency.** Amounts are reported in currency units.

- **SQL and Power BI describe patterns but do not predict.** Machine learning is outside the scope of this project.

# Conclusion and Future Improvements

## **Conclusion**
Fraud in this data is small in count but heavy in money. It is concentrated in TRANSFER and CASH_OUT, in the night hours and in larger amounts, and it is steady over time. The current alert is accurate but catches almost nothing (0.19%). Simple rules on amount and time, used together, can catch much more fraud, at the cost of stopping more honest transactions.

## **What I learned**

- Summarizing a large table in SQL views keeps Power BI fast and makes every number traceable.
- Always compare dashboard numbers with SQL. This caught a measure that read the wrong view.
- For rare events, rates tell a different story from counts, so both are needed.
- Results must be read together with the limits of the data.

## **Future improvements**

- Repeat the analysis on real data, with a proper split into training and test periods.
- Add the combined rule to the rule view and the dashboard.
- Add customer and receiver history (account age, first-time receiver, usual balance).
- Build a machine-learning model and compare it with the rules using precision and recall.
- Automate the refresh of the views and the dashboard, and monitor the rules every month.

## Author

**Soumen Biswas**
(Data Science graduate, Data Science and Analytics Intern at Zidio Development)

Developed as part of a data science and analytics internship project with Zidio Development (Month Two).

- GitHub: (https://github.com/hereissoumenbiswas)
- LinkedIn: (https://www.linkedin.com/in/hereissoumenbiswas/?isSelfProfile=true)







