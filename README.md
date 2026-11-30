# UPI / PhonePe Transaction Analytics Dashboard

Interactive Excel dashboard analysing **~5 lakh UPI transactions** across PhonePe, Google Pay, Paytm, and other apps for **May 2026**.

> **Note:** The full workbook (`phonePay analysis.xlsx`) is **~too large for GitHub** (500k+ row fact table + charts). This repo documents the project with dashboard screenshots, schema, and key insights. Open the local Excel file to explore the live dashboard.

---

## Dashboard Preview

### Overview

![UPI Dashboard Overview](screenshots/01_dashboard_overview.png)

KPI cards, app market share, status mix, state-wise amount, daily trend, and transaction-type breakdown.

### Peak Usage Patterns

![Peak Usage Patterns](screenshots/02_peak_patterns.jpg)

Hour × weekday heatmap, evening peak at **7–8 PM**, and bank-wise amount ranking.

### Risk & Cashback Insights

![Risk Cashback Insights](screenshots/03_risk_insights.jpg)

Fraud flags, cashback totals, success mix, and weekday volume comparison.

---

## Key Metrics at a Glance

| Metric | Value |
|---|---|
| Total transactions | **502,887** |
| Total amount | **₹44.25 Cr** |
| Total cashback | **₹34.63 L** |
| Avg ticket size | **₹880** |
| Success rate | **91.0%** (457,633) |
| Failed | 35,213 (7.0%) |
| Pending | 9,996 |
| Suspected fraud | **17,089** (3.4%) |
| Period | May 2026 |

---

## Insights

- **PhonePe leads** with ~**49.8%** of transaction amount, followed by Google Pay (~21%) and Paytm (~14%).
- **Maharashtra, Karnataka, and Delhi** are the top states by amount (~₹4.5 Cr each).
- **P2M** is the largest transaction type (~₹18.9 Cr), then P2P and bill payments.
- Volume spikes in the **evening (7–8 PM)**; Fri–Sun carry higher weekday totals.
- **HDFC** and **SBI** lead among banks linked to transactions.
- ~**3.4%** of transactions are flagged as suspected fraud.

---

## Dataset Schema

Sheet: `data` (502,887 rows)

| Column | Description |
|---|---|
| `Transaction_ID` | Unique UPI transaction id |
| `Day` / `Transaction_Date` / `Hour` / `Transaction_Time` | Temporal fields |
| `UPI_App` | PhonePe, Google Pay, Paytm, Amazon Pay, BHIM, Cred Pay, WhatsApp Pay |
| `Customer_ID`, `Age_Group`, `Gender` | Customer demographics |
| `State`, `City` | Geography |
| `Merchant_Name`, `Merchant_Category` | Merchant context |
| `Transaction_Type` | P2M, P2P, Bill Payment, Online Shopping, Recharge, etc. |
| `Payment_Mode` | UPI ID, QR Scan, Bank Account, Mobile Number, … |
| `Bank_Name` | Issuing / linked bank |
| `Amount_INR`, `Cashback_INR`, `Transaction_Fee_INR` | Money fields |
| `Status` | Success / Failed / Pending / Refunded |
| `Failure_Reason` | Reason when not successful |
| `Device_OS` | Android / iOS |
| `Risk_Score`, `Is_Suspected_Fraud` | Risk indicators |

Supporting sheets: `Sheet2` (pivots), `image matrices` (matrix helpers), `UPI Dashboard` (visual dashboard).

---

## Workbook Structure

```
phonePay analysis.xlsx
├── data              → raw transaction fact table (~503k rows)
├── Sheet2            → pivot summaries & KPIs
├── image matrices    → share matrices / heatmap source
└── UPI Dashboard     → interactive dashboard (charts, slicers, KPIs)
```

---

## How to Explore Locally

1. Clone this repo (or keep the Excel file next to these docs).
2. Open `phonePay analysis.xlsx` in **Microsoft Excel** (Office 365 / Excel 2021+ recommended for slicers).
3. Go to the **UPI Dashboard** sheet.
4. Use slicers / filters (app, state, status, etc.) to drill down.

Optional: load the `data` sheet into Power BI / Power Query for your own visuals.

---

## Tech Stack

- **Microsoft Excel** — dashboard, pivots, charts, slicers  
- **Power Query / PivotTables** — wrangling & aggregation  
- Dataset: synthetic / practice UPI transaction log (May 2026)

---

## Repository Contents

```
├── README.md
├── .gitignore
└── screenshots/
    ├── 01_dashboard_overview.png
    ├── 02_peak_patterns.jpg
    ├── 03_risk_insights.jpg
    └── upi-icon.jpg
```

The large Excel source is intentionally **gitignored**. Add a download link (Google Drive / OneDrive / Dropbox) below if you host it elsewhere:

**Full dataset:** https://docs.google.com/spreadsheets/d/19cWx3isO6qyzxitJP601byNk7LKy4B9n/edit?usp=sharing&ouid=102528583969961579117&rtpof=true&sd=true

---

## Author

Built as a UPI / PhonePe payment analytics dashboard project for portfolio & GitHub showcase.
