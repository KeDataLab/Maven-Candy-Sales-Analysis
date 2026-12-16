# 🍬 US Candy Distributor — Sales & Logistics Intelligence

An end-to-end Business Intelligence solution analyzing sales performance, product margins, customer geography, and fulfillment logistics for a national candy distributor. 

This project demonstrates advanced relational data modeling in **SQL Server (T-SQL)**, Star Schema architecture, explicit **DAX** measure design, and an interactive executive report in **Power BI Desktop**.

---

## 📌 Table of Contents
1. [Project Overview & Business Problem](#-project-overview--business-problem)
2. [Data Architecture & Modeling](#-data-architecture--modeling)
3. [SQL Engineering & Data Cleaning](#-sql-engineering--data-cleaning)
4. [Power BI Dashboards](#-power-bi-dashboards)
5. [Key Business Insights](#-key-business-insights)
6. [Strategic Recommendations](#-strategic-recommendations)
7. [Repository Structure](#-repository-structure)

---

## 🏢 Project Overview & Business Problem

Management of a national candy distributor needed actionable clarity across two primary operational areas:
* **Product Profitability & Target Tracking:** Determine which candy divisions drive top-line revenue versus bottom-line margin, and track divisional performance against targets.
* **Logistics & Regional Cost Allocation:** Evaluate customer order patterns, shipment mode distribution, and operating cost concentration across geographic regions.

---

## 🗄️ Data Architecture & Modeling

The original data was provided as a flat transactional export alongside secondary dimension and geographic lookup tables (`uszips`). 

To maximize query speed, eliminate redundant data, and optimize DAX filter context, the database was re-architected into a **Star Schema**:

* **`Fact_Sales`** (Grain: 1 line item per order) — `Row_ID`, `Order_ID`, `Order_Date`, `Ship_Date`, `Customer_ID`, `Product_ID`, `Ship_Mode`, `Sales`, `Units`, `Gross_Profit`, `Cost`.
* **`Fact_Targets`** (Grain: 1 target per division) — `Division`, `Target`.
* **`Dim_Customer`** (Grain: 1 unique customer) — `Customer_ID`, `Country_Region`, `State_Province`, `City`, `Postal_Code`.
* **`Dim_Product`** (Grain: 1 unique product) — `Product_ID`, `Product_Name`, `Division`, `Factory_ID`.
* **`Dim_Factory`** (Grain: 1 manufacturing site) — `Factory_ID`, `Latitude`, `Longitude`.
* **`Dim_Date`** (DAX Dynamic Calendar) — `Date`, `Year`, `Month Number`, `Month Name`, `Quarter`, `YearMonth`.

---

## 💻 SQL Engineering & Data Cleaning

Key engineering challenges resolved in T-SQL:
* **Relational Normalization:** Deconstructed flat sales records into dedicated dimension tables using `SELECT DISTINCT` and `INTO` DDL statements.
* **Implicit Conversion Clashes:** Handled alphanumeric postal code formats by explicitly casting zip data types during joins to reference tables.
* **Zero-Division Safe Logic:** Implemented `NULLIF(SUM(Sales), 0)` to guarantee query stability across margin and unit rate calculations.
* **Advanced Cost Ranking (CTEs & Window Functions):**
  ```sql
  WITH RouteStats AS (
      SELECT 
          p.Factory_ID,
          c.State_Province AS Customer_State,
          COUNT(s.Order_ID) AS Total_Orders,
          SUM(s.Cost) AS Total_Shipping_Cost,
          SUM(s.Gross_Profit) AS Total_Gross_Profit
      FROM Fact_Sales s
      INNER JOIN Dim_Product p ON s.Product_ID = p.Product_ID
      INNER JOIN Dim_Customer c ON s.Customer_ID = c.Customer_ID
      GROUP BY p.Factory_ID, c.State_Province
  )
  SELECT 
      Factory_ID,
      Customer_State,
      Total_Orders,
      Total_Shipping_Cost,
      Total_Gross_Profit,
      DENSE_RANK() OVER(PARTITION BY Factory_ID ORDER BY Total_Shipping_Cost DESC) AS Cost_Rank
  FROM RouteStats
  WHERE Total_Orders > 5
  ORDER BY Factory_ID, Cost_Rank;
## 📊 Power BI Dashboards

### Page 1: Executive Sales & Margin Performance
Focuses on company revenue, profit margins, monthly sales trajectories, and target achievement by product line.

![Executive Sales & Margin Performance](https://raw.githubusercontent.com/KeDataLab/Candy-Sales-Analysis/main/Images/Overview.png)

---

### Page 2: Logistics Efficiency & Supply Chain Operations
Analyzes operational cost distribution, fulfillment preferences, average order values, and order volume density across US states.

![Logistics Efficiency & Supply Chain Operations](https://raw.githubusercontent.com/KeDataLab/Candy-Sales-Analysis/main/Images/Logistics.png)
