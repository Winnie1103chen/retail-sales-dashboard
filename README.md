# 📊 Retail Sales Performance Dashboard

## Overview

This project analyzes retail sales data using **Power BI** to identify sales trends, regional performance, product performance, and customer segment insights. The dashboard is designed to support business decision-making through interactive visualizations and key performance indicators (KPIs).

---

## Dashboard Preview

### Executive Overview

<img width="2065" height="1142" alt="Executive Overview" src="https://github.com/user-attachments/assets/09c888fd-eaca-4499-93e7-d95949c40672" />


### Product Insights

<img width="2082" height="927" alt="Product Insights" src="https://github.com/user-attachments/assets/4f58cce6-40b2-408e-9d5f-32d99dcd88fa" />

---

## Business Questions

This dashboard answers several business questions, including:

- Which region generates the highest sales?
- Which product categories contribute the most revenue?
- What are the monthly sales trends?
- Which products are the top sellers?
- Which customer segment contributes the most sales?

---

## Data Model

A star schema approach was used to organize sales data:
 
Fact Table:
- Sales Transactions

Dimension Tables:
- Date
- Customer
- Product
- Region
  
---

## Tools Used

- Power BI
- Power Query
- DAX
- Microsoft Excel
- GitHub

---

## Key Metrics

- Total Sales
- Total Orders
- Average Order Value (AOV)

---

## Dashboard Features

### Executive Overview

- Total Sales KPI
- Total Orders KPI
- Average Order Value
- Monthly Sales Trend
- Sales by Category
- Sales by Region

### Product Insights

- Top 10 Products by Sales
- Sales by Sub-Category
- Sales by Customer Segment

---

## Key Insights

- West region generated the highest sales among all regions.
- Consumer customers accounted for **50.76%** of total sales.
- Product sales are concentrated within a small number of top-performing products.
- Sales trends can be monitored over time to identify seasonality and business growth.

---

## Data Modeling

A dedicated **Date Table** was created to support time-based analysis and improve report flexibility.

---

## Data Source

Sample-Superstore.csv Dataset (public sample dataset)

---

## Repository Structure

```
retail-sales-dashboard
│
├── README.md
├── data/
│   └── Sample-Superstore.csv
├── powerbi/
│   └── Retail_Sales_Dashboard.pbix
└── screenshots/
    ├── executive-overview.png
    └── product-insights.png
```

---

## Future Improvements

- Add Year-over-Year (YoY) Sales Analysis
- Add Month-over-Month (MoM) Growth
- Create interactive slicers
- Add profitability analysis when profit data becomes available
- Publish the dashboard to Power BI Service
