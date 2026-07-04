# Financial Transaction Monitoring & MIS Dashboard

An end-to-end financial reporting project demonstrating how raw transaction data can be transformed into an automated Management Information System (MIS) dashboard for operational reporting and transaction monitoring.

The project focuses on building reporting-ready datasets using Python and presenting business insights through an interactive Excel dashboard.

---

## Dashboard Preview:

![Excel Dashboard Preview](dashboard-preview.png)

---

## Project Objective:

Organizations process millions of financial transactions every day and require timely reporting to monitor operational performance, identify unusual activity, and support business decision-making.

This project simulates a reporting workflow by generating automated reporting datasets from raw transaction data and visualizing key performance indicators through an executive MIS dashboard.

---

## Dataset:

The dataset contains over **6.3 million financial transactions** and includes:

- Transaction Type
- Transaction Amount
- Origin and Destination Accounts
- Account Balances
- Fraud Indicators
- Transaction Timeline

---

## Tools Used:

- Python
- Pandas
- NumPy
- Microsoft Excel
- Power Query

---

## Project Workflow:

### 1. Data Preparation

Raw transaction data was cleaned and audited using Python.

This included:

- Data quality checks
- Duplicate and missing value validation
- Business profiling
- Transaction pattern analysis

---

### 2. Reporting Dataset Generation

Python was used to automate the creation of reporting tables required for management reporting.

Generated reports include:

- KPI Summary
- Transaction Summary
- Daily Transaction Summary
- Exception Report
- Destination Account Summary
- Risk Summary

These reports are exported automatically as CSV files and serve as the reporting layer for Excel.

---

### 3. Excel Reporting

The generated reporting tables were imported into Excel using Power Query.

The dashboard includes:

- Executive KPI Cards
- Transaction Volume Analysis
- Transaction Value Analysis
- Daily Transaction Trend
- Risk Distribution
- Top Destination Accounts
- Top 10 Exception Transactions

Dynamic formulas and Excel tables were used so the dashboard updates automatically whenever refreshed with newly generated reporting datasets.

---

## Key Business Insights

- CASH_OUT and PAYMENT transactions contribute the highest transaction volumes.
- TRANSFER transactions account for the highest monetary value despite lower transaction counts.
- High-value transactions were isolated into an exception report for operational review.
- Most transactions fall into the Low Risk category, while High Risk transactions represent a relatively small portion of total activity.
- Executive KPI reporting provides a quick operational overview of transaction activity and financial exposure.

---

## Automation

The reporting workflow is designed to reduce manual reporting effort.

Whenever updated transaction data becomes available:

1. Execute the Python reporting pipeline.
2. Updated reporting datasets are exported automatically.
3. Refresh Power Query in Excel.
4. The MIS dashboard reflects the latest reporting data.

This approach separates data preparation from reporting, making the dashboard reusable with future datasets.

---
*Pavni Rastogi*