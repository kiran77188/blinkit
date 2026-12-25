# Blinkit Sales Analysis

### Turning raw sales data into clear business insights

**Tools used:** SQL | Python | Excel | Power BI

---

## Business Problem

Blinkit is a quick-commerce platform with sales data across multiple outlets and product categories.  
While the company has transactional data, it lacks a clear understanding of:

- Which product categories drive the most revenue
- How different outlet types and sizes perform
- Whether older or newer outlets generate better sales
- How product attributes (like Fat Content) influence performance

The goal of this project was to clean the data and uncover actionable insights that can help improve inventory decisions, outlet strategy, and category focus.

---

## Dataset Overview

- Source: Blinkit sales dataset
- Contains information about products, outlets, sales, and ratings
- Key columns: Item Identifier, Item Type, Item Fat Content, Outlet Identifier, Outlet Size, Outlet Establishment Year, Sales, Rating

---

## Data Cleaning Process

Before analysis, the following cleaning steps were performed using SQL:

- Standardized `Item_Fat_Content` values (`LF`, `low fat` → `Low Fat` | `reg` → `Regular`)
- Fixed incorrect column names
- Checked and handled missing values
- Identified and reviewed duplicate records
- Validated data consistency across key columns

Clean data is essential — messy data leads to wrong business decisions.

---

## Key Insights

### 1. Product Category Performance
Certain item types contribute significantly more to total sales than others.  
**Fruits and Vegetables** and **Snack Foods** emerged as the top revenue-generating categories.

**Business Implication:** These categories should receive priority in inventory planning and promotions.

### 2. Fat Content Impact
Products labeled as **Low Fat** and **Regular** show different sales patterns.  
Understanding this helps in assortment planning and targeting health-conscious customers.

### 3. Outlet Size Matters
Medium-sized outlets consistently generated strong sales performance compared to other sizes.  
This suggests that the medium outlet format may be the most efficient in terms of sales productivity.

### 4. Outlet Age & Sales Trend
Analysis by `Outlet_Establishment_Year` revealed differences in performance between older and newer outlets.  
Using window functions, year-over-year sales growth was also calculated to identify trends.

### 5. Overall Business Health
Key KPIs calculated:
- Total Sales
- Average Sales
- Average Rating
- Number of Items sold

These metrics provide a clear snapshot of overall performance.

---

## Recommendations

Based on the analysis, here are practical recommendations:

1. **Prioritize high-performing categories**  
   Increase stock and visibility for top revenue categories (especially Fruits & Vegetables and Snack Foods).

2. **Optimize outlet strategy**  
   Focus expansion efforts on the medium outlet format, as it shows strong sales efficiency.

3. **Improve data quality processes**  
   Standardize product attributes (like Fat Content) at the data entry stage to reduce cleaning effort in the future.

4. **Monitor older vs newer outlets**  
   Investigate why certain establishment years perform better and replicate successful practices.

---

## Project Structure
blinkit/

├── DATA/               # Raw and cleaned data

├── SQL/                # Data cleaning + Analysis queries

├── Dashboard/          # Power BI dashboard files

└── README.md
---

## How to Explore the Project

1. Check the `SQL` folder for cleaning and analysis queries
2. Review the Power BI dashboard for interactive visualizations
3. Read the insights above for the business story behind the numbers

---

## Skills Demonstrated

- Data Cleaning with SQL
- Exploratory Data Analysis
- Business KPI Calculation
- Window Functions (LAG for growth analysis)
- Data Storytelling & Insight Generation
- Dashboarding with Power BI

---

**Author:** Kirankc  
**Goal:** To become a Data Analyst who doesn’t just show numbers — but tells the story behind them.