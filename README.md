# 💳 NovaWallet Sales Dashboard

A Power BI dashboard analyzing sales and transaction activity for NovaWallet, a mobile money platform, covering payment methods, revenue trends, customer segments, and transaction outcomes.

![Dashboard](images/novawallet_dashboard.png)
*NovaWallet Sales Dashboard*

## 📌 Overview

This dashboard breaks down NovaWallet's transaction data to answer questions a sales or operations team would want to track:

* Which payment methods are most used, and does that vary by region?
* How is revenue trending over time?
* What does the customer base look like by gender and segment?
* Which service types generate the most value per transaction?
* How many transactions succeed, fail, or get flagged by status?

## 📊 Data Source

The dataset was provided as part of a Power BI training exercise, covering customer, branch, and transaction records for a fictional mobile money platform, with fields for payment method, service type, transaction status, transaction amount (GHS), and customer demographics.

## 🧮 Data Modeling

The model follows a star schema with three tables:

* **Transactions_Fact** — the central fact table, holding transaction-level records (amount, payment method, service type, status, date)
* **Customers_Dim** — customer details, including gender and customer segment
* **Branches_Dim** — branch information linked to transactions

Rather than building custom DAX measures, this report relies on Power BI's built-in aggregations (Sum, Average, Count) applied directly to fields, keeping the model lightweight while still supporting all the visuals and filtering.

## 🛠️ Visuals and Filtering

The report page is built around a title banner, one multi-row card, four charts, and one slicer:

**Visuals:**

| Visual | Type | What it shows |
|---|---|---|
| Payment Method by Region | Column | Count of transactions by payment method, broken down by region |
| Revenue Trends Over Time | Line | Total transaction amount (GHS), drillable by Year, Quarter, and Month |
| # Customers | Card | Customer count split by gender, with icon styling |
| Distribution of Service Type | Pie | Average transaction amount by service type |
| Transaction Status | Clustered Bar | Count of transactions by status (e.g. successful, failed, pending) |

**Slicer:** Customer Segment, allowing the dashboard to be filtered live by segment.

## 💡 Key Insight

Transaction volume is overwhelmingly healthy: of roughly 6K transactions, 5.4K are completed, with only 0.3K pending and 0.3K failed. Revenue is fairly evenly spread across service types too, with Airtime (GHC 614.3K), Transfer (GHC 611.8K), Withdrawal (GHC 605.2K), Deposit (GHC 598.4K), and Bills Payment (GHC 580.4K) all landing within a tight range, suggesting no single service dominates usage. The customer base skews slightly male (3.31K vs. 2.69K female), and is fairly balanced across segments, with Adult (1,646) and Senior (1,511) customers ahead of Business (1,475) and Youth (1,368). Revenue over time is cyclical rather than steadily trending upward, swinging between roughly GHC 90K and GHC 120K per period with repeated peaks and dips, which points to seasonal or campaign-driven activity rather than organic growth. On the regional side, Upper East leads in payment method usage, with Cash as the dominant method across nearly every region.

## 🧰 Tools Used

* Power BI Desktop, using:
  * A star schema model with Transactions_Fact, Customers_Dim, and Branches_Dim
  * Built-in aggregations (Sum, Average, Count) for KPIs and chart values
  * A Date hierarchy, to support drill-down revenue analysis by year, quarter, and month
  * A slicer, for interactive filtering by Customer Segment
  * Column, line, pie, and bar charts, plus a card visual, to build the report page

## 📁 Repository Contents

* NovaWallet_Sales_Dashboard.pbix: full Power BI file with the data model and report page
* images/: dashboard screenshot

## 🔍 How to View

Download NovaWallet_Sales_Dashboard.pbix and open it in Power BI Desktop to explore the report and interact with the slicer. If you don't have Power BI Desktop installed, the screenshot above shows the dashboard in its default filtered state.
