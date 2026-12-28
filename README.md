# DA-ANB27_Excel-Assignment-3-Module-End-Assignment
📌 Project Overview
This project focuses on end-to-end data cleaning, modeling, statistical analysis, and interactive visualization of an **E-commerce Store Dataset** using **Microsoft Excel**. The goal is to transform raw, multi-table retail data into a structured, analysis-ready format and build a dynamic dashboard to uncover sales, customer, and product insights.

🎯 Key Objectives & Methodology
**1. Data Organization & Cleaning**
**Multi-Table Structure**: Organized raw data into structured relational tables (`Sales`, `Product`, `Customer`, and `Store` dimension/fact tabs).
**Text & Format Standardization**: Cleaned customer names and location fields using `TRIM` and `PROPER` functions (e.g., standardizing inconsistent casing and extra whitespace in `Customer` records and country entries).
**Missing Value Imputation**:
  * Imputed missing `Loyalty_Level` entries in the Customer table using the statistical mode (**Platinum**).
  * Resolved missing `Cost` and `Stock` values in the Product catalog using category/sub-category averages.
  * Backfilled missing transactional fields (`Quantity`, `Unit_Price`, `Discount`, and `Total_Amount`) in the Sales table using row-wise calculation relationships.
**Data Validation & Pruning**: Removed irrelevant/redundant columns and validated data types across dates, currency values, and IDs.

2. **Data Modeling & Formulas**
**Relational Lookups (`XLOOKUP`):** Connected the `Sales` fact table to the `Product` dimension table to dynamically retrieve `Cost Price` per transaction.
**Calculated Metrics & Aggregations:**
  * Engineered `Discount Allowed`, `Profit`, and `Stock Value` columns.
  * Aggregated store-level `Total Sales` and `Total Quantity Ordered` across all 20 stores using `SUMIF` / `SUMIFS`.

3. **Pivot Tables & Descriptive Statistics**
**Descriptive Statistics:** Computed key metrics—including **Mean, Median, Mode, and Standard Deviation**—using Excel functions and the **Analysis ToolPak**.
**Pivot Tables:** Created multi-dimensional Pivot Tables to summarize revenue, profit margins, discount impact, and order volume across regions, categories, and customer segments.

4. **Data Visualization & Interactive Dashboard**
**Charts & PivotCharts:** Designed at least three distinct chart types (e.g., bar/column charts, Pie Charts) alongside dynamic PivotCharts.
**Interactive Dashboard:** Consolidated visuals into a single executive dashboard equipped with **Slicers** and **Timelines** for real-time filtering by store, category, and time period.

🛠️ **Tools & Features Used**
**Microsoft Excel** (Tables, Data Validation, Conditional Formatting)
**Functions:** `XLOOKUP`, `VLOOKUP`, `SUMIF` / `SUMIFS`, `AVERAGEIFS`, `MODE`, `IF`, Text Functions
**Analytics:** Pivot Tables, PivotCharts, Slicers, Analysis ToolPak
