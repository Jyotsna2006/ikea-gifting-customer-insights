# ikea-gifting-customer-insights
Interactive customer retention &amp; RFM segmentation dashboard built with SQL, Python (pandas), and Power BI to identify high-value buyers and quantify customer churn risk.

# Customer Retention, RFM Segmentation & Revenue Analytics

An end-to-end data analytics project built using **SQL Server**, **Python (pandas / Jupyter Notebook)**, and **Power BI**. 

---

## Disclaimer
**IKEA Gifting** is a fictional company name used for design and storytelling in this educational portfolio project. It is not affiliated with, endorsed by, or representative of the real IKEA corporation. All financial figures, customer counts, and business metrics shown in this project are derived entirely from a public, anonymized transactional dataset.

---
## Dashboard & Project Access

- **Live Interactive Dashboard:** [View Live Report Here](https://app.powerbi.com/view?r=eyJrIjoiMWNiNDY2NzUtZjhlZC00OTBlLWE1ZDQtMTVmMjc5YTkyZDc4IiwidCI6ImRkM2U0NjExLWJlMjktNDg2ZC05ODdkLTViYjE2NzEwZjBhZCJ9)


## Project Overview
This project simulates an analytics engagement for a UK-based e-commerce brand selling giftware and home decor (**IKEA Gifting**). The objective was to transform over 1 million rows of raw transactional data into an executive-ready business intelligence dashboard. 

The workflow follows a standard end-to-end analytics pipeline:
1. Defined business goals upfront in a **Business Requirements Document (BRD)**.
2. Cleaned and deduplicated raw transactional data using **SQL Server**.
3. Built **RFM (Recency, Frequency, Monetary)** customer segmentation logic in **Python**.
4. Delivered insights through an interactive 3-page **Power BI** dashboard.

---

## My Thinking Process
Most analytics projects begin with a dataset and work backward to find questions. In this project, I defined the scope, business questions, and metrics in a **Business Requirements Document (BRD)** before querying any data. 

Additionally, I worked directly with the raw **Online Retail II** dataset to handle real data quality issues:
* Resolving mixed date formats across transactional periods.
* Handling invalid row types and null customer identifiers.
* Identifying and removing duplicate transaction records using SQL window functions.

---

## Business Problem
Leadership needed a structured view of customer purchasing behavior to identify high-value buyers and flag customers showing early signs of disengagement, shifting retention efforts from reactive to targeted.

### Business Questions Answered
* Who are the most valuable customers, and how much revenue do they contribute?
* Which customers are at risk of churning?
* How do customer value and retention trend over time (monthly, quarterly, yearly)?
* How do customer value and churn differ across geographic markets?
* What concrete actions should the business take for each customer segment?

---

## Key Findings
* **Revenue Concentration:** Champions represent ~22% of the customer base but generate nearly 68% of total revenue.
* **Churn Risk:** Overall churn sits at **50.86%** (based on a 90-day inactivity cutoff), highlighting retention as a primary business risk.
* **Customer Lifetime Value:** Average customer value varies significantly, ranging from a few hundred for lost customers to several thousand for top-tier Champions.
* **Seasonality:** Revenue displays clear seasonal spikes in Q4, consistent with holiday gifting demand.

---

## Data Source
**Online Retail II Dataset** (UCI Machine Learning Repository, donated by Daqing Chen). 
* **Volume:** 1,067,371 raw transaction rows spanning December 2009 to December 2011.
* **Coverage:** UK-based online retailer specializing in giftware and wholesale/retail orders.

---

## Tech Stack & Tools

| Tool | Purpose in Project |
| :--- | :--- |
| **SQL Server / SSMS** | Data import, cleaning, data type casting, deduplication, and exploration |
| **Python (pandas)** | RFM calculation, quantile scoring, segment assignment, and churn flagging |
| **Jupyter Notebook** | Environment for Python analysis and dataset export |
| **Power BI Desktop** | 3-page interactive executive report (Home, Business Overview, RFM Deep Dive) |
| **DAX** | Custom measures for customer counts, revenue totals, and segment aggregations |

---

## Core Concepts Demonstrated
* **RFM Analysis:** Quantified customer value by scoring Recency, Frequency, and Monetary metrics on a 1-to-5 scale.
* **Customer Segmentation:** Mapped composite RFM scores into business segments (*Champions*, *Loyal*, *At Risk*, *New*, *Needs Attention*, *Lost*).
* **Churn Definition:** Implemented a fixed 90-day inactivity threshold flag to identify disengaged customers.
* **Data Quality Management:** Handled mixed datetime formats, type conversions, and duplicate rows using SQL queries.
* **Dimensional Modeling for BI:** Unified analytical tables to support multi-page report filtering without complex model overhead.
* **Interactive Dashboard Design:** Built bookmark-based toggles, slicers, and dynamic visual layouts in Power BI.

---

## Project Workflow
1. **Requirements Definition:** Wrote the Business Requirements Document (BRD) outlining scope, definitions, and success criteria.
2. **SQL Cleaning:** Corrected data types, resolved mixed date formats, removed 32,907 duplicate rows, and validated totals against raw benchmarks.
3. **Python RFM Modeling:** Processed cleaned SQL exports in pandas, calculated RFM scores (1–5 scale), assigned 5,881 unique customers into segments, and added the 90-day churn flag.
4. **Power BI Reporting:** Combined segment data with transactional metrics to build a 3-page report.

---

## Dashboard Structure
* **Page 1 — Home:** Executive cover page, navigation controls, and project glossary.
* **Page 2 — Business Overview:** High-level KPIs (Total Customers, Total Revenue, Churn %, Avg Customer Value), revenue/customer toggles, and time-trend visuals.
* **Page 3 — RFM Analysis:** Segment breakdown table, R/F/M score metrics, segment value distributions, and churn trends.

---

## Code Snippets

### SQL: Handling Mixed Date Formats
```sql
SELECT
    Invoice, StockCode, Description, Quantity,
    COALESCE(
        TRY_CONVERT(datetime2, InvoiceDate, 120),
        TRY_CONVERT(datetime2, InvoiceDate, 105)
    ) AS InvoiceDate,
    TRY_CONVERT(decimal(10,2), Price) AS Price,
    Customer_ID, Country
INTO dbo.RetailCombined
FROM dbo.[Year 2009-2010];
```
### Python: RFM Quantile Scoring
```
rfm['R_Score'] = pd.qcut(rfm['Recency'], 5, labels=[5, 4, 3, 2, 1]).astype(int)
rfm['F_Score'] = pd.qcut(rfm['Frequency'].rank(method='first'), 5, labels=[1, 2, 3, 4, 5]).astype(int)
rfm['M_Score'] = pd.qcut(rfm['Monetary'], 5, labels=[1, 2, 3, 4, 5]).astype(int)
```
---

## Conclusion & Business Impact
This project successfully transformed over 1 million raw transaction records into a structured, decision-ready analytics system. By moving from reactive marketing to data-driven RFM segmentation, the business can now:
* **Protect Core Revenue:** Focus retention programs on the **Champions** segment, which accounts for ~68% of overall sales.
* **Proactively Prevent Churn:** Target at-risk customers (50.86% overall churn rate) with automated re-engagement campaigns before total drop-off occurs.
* **Optimize Budget Allocation:** Shift promotional spend away from low-value/lost segments toward high-potential repeat buyers.

## Next Steps & Future Enhancements
* **Predictive Churn Modeling:** Upgrade from a static 90-day rule to machine learning algorithms (e.g., Logistic Regression, Random Forest) for dynamic churn probability scoring.
* **Automated Data Pipeline:** Transition the manual SQL-to-Python export into an automated ETL pipeline using Python or SQL orchestration scripts.
* **Real-Time Integration:** Connect Power BI directly to a SQL database cloud instance for continuous reporting.
