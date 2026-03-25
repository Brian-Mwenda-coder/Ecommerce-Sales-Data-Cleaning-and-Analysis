# Ecommerce-Sales-Data-Cleaning-and-Analysis

## Project Overview
This project performs data cleaning, exploration, and analysis on an e-commerce sales dataset using SQL Server. The raw data was imported from ecommerce_sales.xlsx into the table [Portfolio Project].[dbo].[ecommerce_sales].
The analysis focused on:

- Standardizing and cleaning inconsistent data.
- Calculating key performance metrics (totals, averages, rankings).
- Identifying business trends using aggregations and window functions.

The SQL script (Ecommerce Sales.sql) contains all queries executed during this process. The dataset contains ~104 records with typical e-commerce fields (customer details, orders, products, categories, pricing, payment methods, order status, and sales totals).

## Data Source
Ecommerce sales data: The primary data used in this analysis is 'ecommerce_sales.xlsx' containing detailed information about sales made by a company 

## Data Issues Identified
The raw Excel data had several quality problems:

- Inconsistent column names (e.g., Customer_Name, Order_ID, Total, extra spaces in Product).
- Negative quantities and sales values (likely refunds or entry errors).
- Non-numeric values in Price and Quantity (e.g., "abd", "four hundred", "300$", "-100").
- Inconsistent casing and values in Category and Product (e.g., "sports" vs. "Sports", "ELECTRONICS" vs. "electronic", "nan", empty fields).
- Missing/NULL values in Quantity, Price, and Sales.
- Invalid Order_Date formats (Excel serial numbers, "Jan 5 2023", "abc").
- Duplicate or near-duplicate rows (e.g., repeated records for IDs 142, 146, 175).
- Some rows missing the final Sales value entirely.

These issues were partially addressed in the SQL workflow before deriving insights.

## Key Insights
The queries and data reveal the following business patterns:

1. Customer Base & Order Volume
There are dozens of unique customers, but order volume is modest (~100 records). Some customers appear more than once, indicating early signs of repeat business.
2. Sales Concentration
Sales are heavily skewed toward a few high-value orders and products. Window functions and ranking queries highlight top-performing items (e.g., certain Shoes, Jackets, Laptops, and Books). Total sales across all orders can be computed directly from the Sales column after the ABS update.
3. Category Performance
The `SUM(Price) GROUP BY Category` query shows clear leaders (Books, Electronics, Sports, Clothing, and Home appliances dominate). However, inconsistent naming (e.g., "sports" vs. "Sports") means some totals were fragmented before standardization.
4. Order Status Challenges
A notable portion of orders are in "Processing", "Cancelled", or "Returned" status. This reduces realized revenue and points to fulfillment bottlenecks or product mismatches.
5. Average Order Value
The `AVG(COALESCE(Sales, 0))` calculation provides a realistic baseline (accounting for NULLs). Many orders have missing or zero values, pulling the average down if not handled.
6. Data Quality Impact
Negative quantities/sales and non-numeric entries artificially distorted totals until cleaned. Duplicates and "nan" categories further reduce trust in raw reports.

Overall, the business generates revenue across diverse categories but suffers from operational friction (cancellations, returns, data errors) that limits scalability.

## Recommendations to Improve Sales
Based on the cleaned data and insights, here are actionable steps to boost revenue and efficiency:

1. Fix Data Entry at the Source
- Enforce numeric validation for Price, Quantity, and Sales.
- Standardize categories and products using dropdowns or lookup tables.
- Convert dates to a consistent format during import.
- Implement automated cleaning scripts (Python/Pandas or SQL jobs) to catch NULLs and duplicates before they reach the database.

2. Reduce Cancellations and Returns
- Investigate root causes (e.g., via customer feedback or additional columns).
- Improve product images, detailed descriptions, and accurate sizing/compatibility info.
- Offer clearer delivery timelines to cut "Processing" delays.
- Introduce quality checks or supplier vetting for high-return categories.

3. Focus Marketing on Winners
- Promote top-ranked products and high-performing categories identified by the ranking and GROUP BY queries.
- Create targeted campaigns (email, social, bundles) around best-sellers (e.g., Books and Electronics).
- Use the partitioned totals to identify cross-selling opportunities (e.g., pair Sports gear with related Clothing).

4. Drive Customer Retention
- Segment the distinct CustomerName list for loyalty programs, discounts on repeat purchases, or personalized recommendations.
- Analyze payment methods (Cash on Delivery vs. cards) to see which correlate with lower cancellation rates.

5. Operational Improvements
- Streamline fulfillment to move orders out of "Processing" faster.
- Monitor average sales and total-by-status metrics monthly to track improvements.
- Add time-based analysis (once dates are fully cleaned) to spot seasonal trends.

6. Next-Level Analytics & Tools
- Import cleaned data into Power BI or Tableau for visualizations (sales by category, top customers, status breakdown).
- Build a full ETL pipeline for ongoing data quality.
- Explore forecasting models to predict future sales and optimize inventory.


Implementing these changes should reduce lost revenue from cancellations/returns, improve data reliability, and focus growth on proven high-performing areas.

















