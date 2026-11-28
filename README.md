# Olist E-commerce Sales Analysis (Python + SQL)

## Objective
Find where the business earns revenue and what hurts customer satisfaction.

## Tools
Python (pandas, matplotlib, seaborn), SQL (SQLite), Jupyter

## Dataset
Brazilian E-Commerce Public Dataset by Olist (~99K orders, 9 tables)

## Key Insights
1. Revenue grew strongly from 2017 to 2018, with a spike in Nov 2017 (Black Friday).
2. health_beauty, watches_gifts and bed_bath_table are the top 3 categories by revenue.
3. watches_gifts earns more than bed_bath_table with far fewer items sold (higher price per item).
4. Late deliveries (7,700 orders, ~8%) have an average review of 2.57 vs 4.29 for on-time orders, a drop of 1.72 points.

## SQL Concepts Used
JOIN, GROUP BY, CTE, window functions (RANK, LAG), CASE WHEN

## Charts
![Revenue](images/monthly_revenue.png)
![Categories](images/top_categories.png)
![Delivery vs Review](images/delivery_vs_review.png)

## Recommendation
Improve delivery estimates and logistics, since late delivery is the biggest driver of low ratings.
