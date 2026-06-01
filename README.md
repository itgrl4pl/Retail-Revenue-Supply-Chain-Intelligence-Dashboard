# Retail Revenue & Supply Chain Intelligence Dashboard

## Executive Project Overview
This interactive Power BI dashboard provides a deep-dive diagnostic analysis of a regional retail and wholesale distribution network. Managing **$1.028M in total combined sales** across **290 suppliers** and **29,967 transaction records**, the system bridges the gap between logistical operations and revenue optimization. 

The dashboard identifies core revenue drivers, seasonal purchasing spikes, supplier performance metrics, and channel distribution splits to enable data-driven inventory and procurement decisions.

---

## Key Business & Operational Insights

### 1. Wholesale Dominance (Channel Split)
* **Warehouse Sales:** Accounts for **80.14% ($824.28K)** of the total revenue matrix.
* **Retail Sales:** Accounts for **19.86% ($204.22K)**.
* *Strategic Takeaway:* The business model functions primarily as a B2B distributor. Operational optimization should prioritize warehouse throughput and wholesale partner retention.

### 2. Product Portfolio Architecture
* **Primary Drivers:** **Liquor** ($697K in warehouse sales) and **Wine** ($82K retail, $60K warehouse) dominate the inventory lifecycle.
* **High-Velocity Retail:** While Liquor rules the warehouse, **Non-Alcoholic** items achieve the highest average retail sales frequency per item type, making them vital for front-of-house foot traffic and retail cross-selling.

### 3. Supply Chain Concentration & Seasonality
* **Top Performers:** **Crown Imports** ($192.4K) and **Anheuser-Busch Inc** ($147.6K) control the highest market share.
* **Seasonality Spikes:** Sales trends display extreme cyclical fluctuation, with a major revenue surge occurring around **Month 7**, driven heavily by a **$95.3K peak** from Crown Imports and **$79.4K** from Anheuser-Busch. Procurement cycles must scale up 30 days prior to counter stockouts during this window.

---

## Tech Stack & Architecture
* **Analytics Platform:** Microsoft Power BI Desktop
* **Data Modeling:** Star Schema architecture with distinct Fact and Dimension tables.
* **DAX Formulas:** Implemented custom Time-Intelligence functions for Month-over-Month (MoM) growth calculations and rolling averages.
* **Data Cleansing:** Power Query (ETL processing for parsing system errors, negative values, and uniform categories).

---

## Dashboard Architecture & Views

### 1. Monthly Sales Trends & Seasonality Page
* High-level KPIs tracking Total Combined Revenue, Active Suppliers, and Item Count.
* Interactive time-series charts displaying Sales Volume vs. MoM Growth percentage.
* Dual-axis distribution tracking channel breakdowns (Retail vs. Warehouse).

<img width="880" height="503" alt="Retail-Revenue-Supply-Chain-Intelligence-Dashboard(Monthly Sales and Seasonality)" src="https://github.com/user-attachments/assets/29fec122-bdcc-4ca6-91e8-737d9e9aff49" />


### 2. Supplier & Category Performance Page
* Granular breakdown of supplier margins and average retail sales trends.
* Dynamic matrices detailing monthly peak sales windows by supplier to track supply chain seasonality.
* Matrix filtering across product segments (Beer, Wine, Liquor, Non-Alcoholic).
* 
<img width="888" height="518" alt="Retail-Revenue-Supply-Chain-Intelligence-Dashboard(Supplier and Category Performance)" src="https://github.com/user-attachments/assets/596c27fd-b57b-46b9-b504-f811ea7dc3f6" />



---

## 🚀 How to Run the Project
1. Download or clone this repository to your local machine.
2. Ensure you have **Power BI Desktop** installed.
3. Open the file `Retail Revenue Intelligence.pbix`.
4. If prompted, connect your underlying database/CSV data source or explore the pre-compiled layout structure.
