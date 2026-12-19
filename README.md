# E-Commerce Sales Analysis

## About the Project

This project is based on an e-commerce database. I used SQL to explore customer orders, product sales, payments and purchasing patterns. The main goal was to understand the data and identify useful business insights from it.

## Tools Used

- MySQL
- MySQL Workbench
- SQL

## Analysis

I used SQL to analyze different parts of the e-commerce data, including:

- Customer orders and order frequency
- Product demand and sales quantity
- Product revenue
- Customer spending and contribution to recorded payment amounts
- Order values and purchasing patterns
- Payment methods and payment amounts
- Customers with high-value purchases
- Different purchasing patterns among customers

## Approach

I first explored the data using SQL queries to understand the dataset. I then examined the results from different angles and combined related findings to identify useful patterns.

The queries were modified when the initial results did not provide enough information to support an insight. This helped me focus not only on writing SQL queries, but also on understanding what the results mean from a business perspective.

## Project Files

- `Ecommerce_Database_Setup.sql` - Database and table creation with sample data.
- `Ecommerce_Sales_Analysis_Queries.sql` - SQL queries used for the analysis.
- `Ecommerce_Insights_and_Recommendations.txt` - Findings, understanding, and business actions based on the analysis.
- `README.md` - Project overview, tools, analysis areas, and SQL concepts used.

## Key Insights

- Product demand differs across products, with some products selling more units than others.
- High-value orders can contribute significantly to recorded customer spending, even when a customer makes fewer orders.
- A small number of customers can contribute a larger share of the total recorded payment amount.
- Order frequency does not always mean higher total spending.
- Customers can have different purchasing patterns, such as fewer high-value orders or more frequent lower-value orders.
- Payment records include both Paid and Pending payments, so recorded payment amounts should not be treated as actual collected revenue.
- Looking at customer spending, order frequency and product demand together gives a better understanding of the business.

## SQL Concepts Used

- SELECT and filtering
- INNER JOIN
- GROUP BY and HAVING
- Aggregate functions
- Subqueries
- CTEs
- EXISTS and NOT EXISTS
- Window functions
- RANK and DENSE_RANK
- Date-based analysis

## Project Status

Completed as a SQL-only e-commerce analysis project with 30 analysis queries, 6 business insights and a final conclusion.