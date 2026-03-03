# 📊 Superstore Performance Dashboard

An interactive Power BI dashboard analyzing sales, profit, and customer performance using the Superstore dataset.

---

## 🔎 Project Overview

The Superstore Performance Dashboard was built to simulate a real-world retail business scenario where management needs clear insights into revenue trends, profitability, and regional performance.

This project focuses on transforming raw sales data into meaningful business insights using data modeling and DAX in Power BI.

---

## 🎯 Business Objectives

The dashboard answers the following key business questions:

- What is the overall sales and profit performance?
- Which regions and categories drive the most revenue?
- Are there products with high sales but low profitability?
- How is performance trending year-to-date (YTD)?
- Which customers contribute the most revenue?

---

## 🛠 Tools & Technologies

- **Power BI Desktop**
- **Power Query** (Data Cleaning & Transformation)
- **DAX (Data Analysis Expressions)**
- **Data Modeling**
- CSV Dataset

---

## 🧩 Data Preparation & Modeling

- Cleaned and transformed raw data using Power Query  
- Standardized date formats and handled inconsistencies  
- Created relationships between fact and dimension tables  
- Built a dedicated **Date Table** for time intelligence calculations  
- Applied star schema modeling principles  

---

## 📈 Key KPIs Implemented

- Total Sales  
- Total Profit  
- Profit Margin %  
- Year-to-Date (YTD) Sales  
- Top 5 Customers  
- Region-wise Sales Performance  
- Category & Sub-Category Profit Analysis  

---

## 🧠 Sample DAX Measures

```DAX
Total Sales = SUM(Superstore[Sales])

Total Profit = SUM(Superstore[Profit])

Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)

YTD Sales = TOTALYTD([Total Sales], 'Date'[Date])
```

---

## 📊 Dashboard Features

- Interactive slicers (Region, Category, Date)
- Drill-down capability
- Dynamic KPI cards
- Matrix visualization for category-level comparison
- Time intelligence analysis (YTD trends)
- Clean and business-focused UI design

---

## 📷 Dashboard Preview

### 🔹 Overview Page
![Overview](Overview.png)

### 🔹 Deep Dive Analysis Page
![Deep Dive](Deep_dive_analysis.png)

---

## 💡 Key Insights

- The **West region** generated the highest overall revenue.
- The **Technology category** contributed significantly to total profit.
- Certain sub-categories showed strong sales volume but low profit margins.
- A small group of customers contributes a large share of total revenue.

---

## 🚀 Skills Demonstrated

- Business problem understanding  
- Data modeling concepts  
- Writing optimized DAX measures  
- Time intelligence calculations  
- Interactive dashboard design  
- Insight-driven storytelling  

---

## 👤 Author

**Shubham Chaudhary**  
Aspiring Data Analyst | Power BI Enthusiast  
GitHub: https://github.com/shubhamChaudhary-data  

---

## ⭐ Project Status

Completed and open for feedback.
