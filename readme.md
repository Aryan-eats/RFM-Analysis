
# RFM Analysis Project (By Risha)

## Overview
This project is my personal exploration and implementation of RFM (Recency, Frequency, Monetary) Analysis using SQL. I chose this project to deepen my understanding of customer segmentation and data-driven marketing strategies. All queries and logic are written and tested by me, and the approach reflects my own learning journey.

## What is RFM Analysis?
RFM Analysis is a powerful technique used to segment customers based on their purchasing behavior:
- **Recency**: How recently a customer made a purchase
- **Frequency**: How often they purchase
- **Monetary Value**: How much they spend

## My Approach
- **Data Cleaning**: I started by exploring the dataset, handling missing values, and correcting data types for accurate analysis.
- **Feature Engineering**: Calculated RFM metrics using SQL window functions and CTEs.
- **Segmentation**: Used quantiles to assign RFM scores and created custom customer segments based on business logic.
- **Insights**: Interpreted the results to identify best, loyal, new, and at-risk customers.

## Key Learnings
- Improved my SQL skills, especially with window functions and CTEs.
- Understood the importance of data cleaning before analysis.
- Learned how to translate business questions into SQL queries.
- Gained insights into customer behavior and segmentation.

## How to Use
1. Import your sales data into a SQL database (I used a table called `customer_transactions`).
2. Run the queries in `rfm_query_analysis.sql` step by step.
3. Review the output to see customer segments and RFM scores.

## Customization
All logic and queries are written from scratch and can be adapted for different datasets or business needs. 

---

