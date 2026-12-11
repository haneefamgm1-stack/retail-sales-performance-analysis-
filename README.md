# retail-sales-performance-analysis-
## mini project overview
This project prepares sales data in Microsoft Excel and Power Query,then analyses in Microsoft Power BI through a three page interactive dashboard
The dashboard covers:-sales details, customer details & shipping details
## Project Objective
A company selling various products across multiple cities wants to analyze its sales performance, profitability, and discount impact to make data-driven business decisions. The management lacks a consolidated view of key metrics such as total sales, profit, units sold, and discount trends, which are crucial for identifying growth opportunities and optimizing pricing strategies.

🎯 Objectives:
Analyze Overall Sales Performance – Track total sales, profit, and discounts across different regions and product categories.
Identify Top-Performing Products & Markets – Determine which cities and products contribute the most revenue.
Understand Seasonal Trends – Examine monthly and yearly sales trends to optimize inventory and marketing strategies.
Assess the Impact of Discounts – Investigate whether higher discounts lead to increased profit or reduced margins.

## 📊 Expected Outcome:
A Power BI Dashboard that provides a real-time, interactive visualization of sales data. Actionable insights to improve profitability, optimize discount strategies, and enhance market segmentation. Data-driven decision-making for future sales and marketing strategies.

## Summary:
The Sales Analysis Dashboard provides an interactive and insightful visualization of sales performance, focusing on key business metrics. It enables data-driven decision-making by analyzing total sales, profit, discounts, and sales trends across different segments, products, and time periods.

## Key Features-
Interactive and User-Friendly Dashboard
KPIs Tracked: Total sales, profit, quantity sold, discount rates, and order volume
Sales Trend Analysis: Monthly and yearly trends for sales and profit.
Category Performance: Identify top-performing and underperforming products.
Regional Insights: Sales breakdown by city and region.
Visual Elements: Bar charts, line graphs, cards, and filters for a rich interactive experience.

## Tools & Technologies-
Power BI Desktop -

Power Query- for data transformation.

DAX -for creating measures and KPIs.

Excel- cleaning dataset

## dataset
.format used for preparation CSV

.field referenced in the project customer name-customer id-order id-age-location(city)-sales amount-profit-region-quantity-discount-shipping details

## 🗂️ Dataset Information
The dataset (retail_sales_dataset.csv) contains 4200 retail sales transactions with the following columns:

Column Name -----	Description

Transaction ID -----	Unique ID for each transaction

Date   ------- 	Date of the transaction

Customer ID  --------Unique ID of the customer

Customer name -------name of customer

Gender-------Gender of the customer

Age   -------	Age of the customer

Product Category------ Category of product purchased (Beauty, Clothing, Electronics)

Quantity------ Number of items purchased

sale amount-------	Price of one unit

profit------- profit from product

city ------ location of customer

order status ------ shipping status of order

shipping cost  ------ transportation cost of order

Total Amount----- Total sales amount of the transaction

## workflow
## 1. Excel---data cleaning
  .remove duplicate values
  .handle missing values
  .find average age
  .calculate profit margin
  .standardization

  ## power BI --- data model & dashboard 
     .transform data in power query 
     .DAX 
     .chart,cards,slicers,button,bookmsrk,

## 🔑 Key Insights
   📱 Electronics is the highest performing sales category, generating $15,56,42,577 in total sales.
   
    > groceries is the lowest performing sales category
    
   🎂 The average customer age is 34.35 years
   
   >identified top-performing product categories by region 
   
