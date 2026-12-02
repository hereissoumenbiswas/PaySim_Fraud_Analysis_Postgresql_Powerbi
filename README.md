# Mobile-Money Fraud Analysis Using PostgreSQL and Power BI

> Fraud type, time, amount, receiver, balance and rule analytics on 6.3 million+ mobile-money transactions

**Tools:**  SQL · PostgreSQL · Power BI · DAX · Dashboard · GitHub &nbsp;|&nbsp; **Dataset:** PaySim &nbsp;|&nbsp; **Status:** Completed


# 2. Project Overview

This project analyzes 6,362,620 simulated mobile-money transactions to find **where, when and how fraud happens**, to check whether the current fraud alert works, and to compare simple detection rules.

The data is checked and summarized in **PostgreSQL**, and the results are shown in a **10-page Power BI dashboard**.

**Why I built it:** to practice a complete analytics workflow, from raw data to business recommendations, on a problem a real fraud team faces. The main business problem:

- Fraud is hard to see: it is not clear which products, hours, amounts and accounts carry the most risk.
- The current alert is almost silent: it fired on only 16 transactions.
- There is no evidence for new rules: the trade-off between catching fraud and stopping honest customers is not visible.

# 3. Objectives

The project answers one main question:

> **Where is fraud concentrated, and which simple rules should be added to catch more of it at an acceptable cost?**

To answer it, the project aims to:

1. Show how big the fraud problem is, in transactions and in money.
2. Find where fraud concentrates: transaction type, hour, day, amount and receiver.
3. Check how well the current alert works.
4. Compare candidate rules on how much fraud they catch and how many honest transactions they stop.
5. Deliver a 10-page dashboard built on validated SQL views.

## 4. Dataset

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

## 5. Tools and Technologies
