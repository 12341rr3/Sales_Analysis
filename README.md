# 📊 Retail Sales Analysis using SQL (PostgreSQL)

## 📌 Project Overview
This project focuses on analyzing retail sales transaction data using **PostgreSQL** to uncover meaningful business insights and understand customer purchasing behavior.

The analysis explores sales performance across product categories, customer demographics, monthly revenue trends, high-value transactions, and shopping patterns based on transaction timings.

The goal is to transform raw retail data into actionable insights that can help businesses make better data-driven decisions.

## 🎯 Project Objectives
- Analyze overall retail sales performance.
- Clean and prepare raw transaction data.
- Identify missing values and standardize customer information.
- Compare revenue and transaction counts across product categories.
- Analyze customer demographics and purchasing behavior.
- Identify high-value transactions and top-spending customers.
- Discover the best-performing sales months.
- Analyze transaction patterns based on time of day.

## 🛠️ Tools & Technologies
- **Database:** PostgreSQL
- **Language:** SQL
- **Concepts:** Data Cleaning, Data Aggregation, Filtering, Joins, GROUP BY, CTEs, CASE Statements, Window Functions, Ranking Functions

## 📂 Dataset Description
The `retail_sales` dataset contains transaction-level retail information, including:

| Column | Description |
|---|---|
| transaction_id | Unique transaction identifier |
| sale_date | Date of transaction |
| sale_time | Time of transaction |
| customer_id | Customer identifier |
| gender | Customer gender |
| age | Customer age |
| category | Product category |
| price_per_unit | Price per product unit |
| quantity | Number of units purchased |
| cogs | Cost of goods sold |
| total_sale | Total transaction amount |

## 🔍 SQL Analysis & Business Questions

This project answers 10 important business questions:

1. Retrieve all transactions for a specific date.
2. Identify Clothing transactions with quantity greater than 2 during November 2022.
3. Calculate total sales revenue and transaction count by product category.
4. Find the average age of customers purchasing Beauty products.
5. Identify transactions with total sales greater than 1,000.
6. Analyze transaction counts by gender and product category.
7. Identify the best-selling month in each year.
8. Find the top 5 customers based on total sales.
9. Calculate the number of unique customers in each product category.
10. Analyze transaction activity across Morning, Afternoon, and Evening shifts.

## 📈 Key Business Insights

The SQL analysis revealed several interesting findings:

- **Top Revenue Category:** Electronics generated the highest sales revenue of 313,810.
- **Customer Demographics:** The average age of customers purchasing Beauty products was 40.39 years.
- **Top Spending Customer:** Customer ID 3 recorded the highest total purchases of 38,440.
- **Monthly Sales Trend:** December was the highest-performing sales month in both 2022 and 2023.
- **Peak Shopping Time:** Evening recorded the highest transaction count with 1,062 transactions.
- **Customer Reach:** Clothing had the highest number of unique customers (149).
- **Sales Performance:** Clothing generated 701 transactions, the highest among the three product categories.

## 💡 Business Value
The analysis demonstrates how SQL can support business decision-making through:

- **Sales Optimization:** Identifying high-performing product categories.
- **Customer Segmentation:** Understanding customer demographics and purchasing patterns.
- **Marketing Strategy:** Targeting high-value customers with personalized campaigns.
- **Inventory Planning:** Identifying seasonal sales trends.
- **Operational Efficiency:** Understanding peak shopping hours to improve staffing and checkout operations.
- **Data-Driven Decisions:** Converting raw transaction records into meaningful business insights.

## 📁 Project Structure

```text
Retail-Sales-Analysis/
│
├── README.md
├── Retail Sales Analysis.sql
├── Retail Sales Analysis.pdf
└── Dataset/
    └── retail_sales.csv
```

*Note: Update the file structure according to the files uploaded to your GitHub repository.*

## 🚀 What I Learned
Through this project, I gained practical experience in:

- Writing SQL queries to analyze real-world business data.
- Cleaning and transforming datasets using SQL.
- Applying aggregate functions and conditional logic.
- Using CTEs and window functions for advanced analysis.
- Extracting business insights from transactional data.
- Solving practical business problems using a data-driven approach.

## 👨‍💻 Author

**Shreyash Jadhav**

Aspiring Data Analyst | SQL | Python | Power BI | Data Analytics
