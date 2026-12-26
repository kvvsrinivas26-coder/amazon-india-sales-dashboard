# amazon-india-sales-dashboard
Student: Kada Veera Venkata Srinivas
Tool used: Microsoft Excel

## Project Overview
This project presents an interactive Excel dashboard for analysing Amazon India sales data. It helps examine sales performance over time and compare performance across product categories, products, order status, payment methods, fulfilment methods and states.

## Dataset
- Original dataset: data/Amazon_Sales_Data_India.xlsx
- Source: Original project dataset supplied for the assignment
- Number of rows: 10,000 data rows excluding header
- Number of columns: 13
- Date range: 2024-01-01 to 2026-08-30
- Columns: Order_ID, Order_Date, Category, Product, Quantity, Unit_Price_INR, Discount_Pct, Total_Sales_INR, Profit_INR, Payment_Method, Fulfillment, Order_Status, Ship_State

## Data Preparation
- Missing values: All 13 columns were checked. No missing values were found.
- Duplicate records: No duplicate rows and no duplicate Order_ID values were found.
- Data types: Order_Date was checked as date, Quantity, Unit_Price_INR, Discount_Pct, Total_Sales_INR and Profit_INR were checked as numeric, and other fields were checked as text.
- Date handling: Original Order_Date column was preserved.
- Cancelled orders: 500 orders are Cancelled and are shown separately in Order_Status analysis.
- Returned orders: 485 orders are Returned and are used to calculate Return Rate.

## KPI Definitions
- Total Sales: SUM of Total_Sales_INR = Rs. 15,57,89,894
- Total Profit: SUM of Profit_INR = Rs. 3,31,67,008
- Total Orders: 10,000
- Profit Margin %: Total Profit / Total Sales * 100 = 21.29%
- Return Rate %: Returned Orders / Total Orders * 100 = 485 / 10,000 * 100 = 4.85%
- Cancellation Rate %: 500 / 10,000 * 100 = 5.00%

## Dashboard Preview
![Amazon India Sales Dashboard](screenshots/dashboard.png)

## Key Findings
- Electronics & Mobiles is the top category with sales of about Rs. 12.36 crore, which is much higher than other categories.
- Maharashtra is the top state with sales of about Rs. 2.96 crore, followed by Karnataka and Delhi.
- UPI is the most used payment method with 4,972 orders, almost half of all orders.
- Amazon (FBA) is the main fulfilment method with 7,054 orders.
- Delivered orders are 8,147, while Cancelled orders are 500 and Returned orders are 485.
- Laptop Backpack is the top product by sales with about Rs. 2.65 crore.

## Recommendations
- Focus more stock and offers on Electronics & Mobiles because it gives the highest sales.
- Improve delivery and offers in Maharashtra, Karnataka and Delhi because these states give high sales.
- Promote UPI offers because most customers prefer UPI payment.
- Reduce returns and cancellations by improving product quality checks and delivery updates.

## How to Use the Dashboard
Use the slicers and filters for Category, Order_Status, Payment_Method, Fulfillment and Ship_State to explore the dashboard. KPI cards and charts update when filters change.

## Limitations
- This is descriptive analysis only, it does not predict future sales.
- Customer details like age and gender are not available in the dataset.

## Repository Contents
- README.md
- data/Amazon_Sales_Data_India.xlsx
- dashboard/Amazon_India_Dashboard.xlsx
- screenshots/dashboard.png

