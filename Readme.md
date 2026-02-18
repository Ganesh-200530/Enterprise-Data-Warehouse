Enterprise Data Warehouse & Executive Sales Performance Dashboard
Project Overview

This project demonstrates the end-to-end implementation of an Enterprise Data Warehouse (EDW) using a modern Bronze–Silver–Gold architecture, followed by building an interactive Executive Sales Performance Dashboard in Power BI.

The solution integrates structured data, applies transformation logic, builds a star schema model, and delivers business insights through KPI-driven visual analytics.

Data Warehouse Architecture

The warehouse follows a layered architecture:<img width="1920" height="1080" alt="Screenshot (592)" src="https://github.com/user-attachments/assets/55a4aa05-89ce-4301-89da-2858f41ee068" />


🥉 Bronze Layer (Raw Data)

- Raw CRM & ERP data ingestion

- Source-level data storage

- No transformations applied

🥈 Silver Layer (Transformed Data)

- Data cleaning

- Null handling

- Standardization

- Business rule implementation

- Data enrichment

🥇 Gold Layer (Analytical Layer – Star Schema)

- Optimized for reporting and BI tools.

⭐ Fact Table

gold_fact_sales

⭐ Dimension Tables

gold_dim_customer

gold_dim_product

gold_dim_date

gold_dim_region

This structure supports efficient aggregation and slicing for analytical queries.

📈 Power BI Dashboard Overview

The final output is an Executive Sales Performance Dashboard providing business-level insights.

🔑 Key Performance Indicators (KPIs)

- Total Revenue

- Total Profit

- Profit Margin (%)

- Total Units Sold

📊 Analytical Insights

📅 Year-over-Year Revenue Growth

📆 Monthly Revenue Trend

🌍 Regional Revenue & Profit Comparison

📦 Category Performance Analysis

👥 Top Performing Customers (Top 5 by Revenue)

The dashboard supports dynamic filtering using:

- Year filter

- Product Category filter

- Regional filter

🛠 Tools & Technologies Used

- Microsoft SQL Server (SSMS)

- T-SQL

- Star Schema Modeling

- Power BI Desktop

- Git & GitHub

- Data Warehousing (Bronze–Silver–Gold)

📂 Repository Structure
Enterprise-Data-Warehouse/
│
├── SQL/
│   └── EnterpriseDW_Full_Script.sql
│
├── PowerBI/
│   └── Executive_Sales_Dashboard.pbix
│
├── Reports/
│   └── Executive_Sales_Dashboard.pdf
│
├── images/
│   └── dashboard_preview.png
│
└── README.md

📸 Dashboard Preview

![Dashboard Screenshot](Dashboard.png)


📌 Key Learnings

- Data Warehouse Design

- Fact-Dimension Modeling

- Data Cleaning & Transformation

- Performance-Oriented Schema Design

- KPI-Based Dashboard Development

- Business Insight Generation

- Version Control with GitHub

🎯 Business Impact

This dashboard enables:

- Executive-level decision making

- Revenue performance monitoring

- Regional and category-level comparison

- Identification of top revenue-generating customers

- Profitability analysis

👨‍💻 Author
Ganesh Yadav
Aspiring Data Analyst
