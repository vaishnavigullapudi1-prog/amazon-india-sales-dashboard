# Amazon-India-Sales-Dashboard
**Student:** Vaishnavi Gullapudi | **Tool used:** Excel 
## 1. Project overview
The Amazon India Sales Dashboard provides an overview of sales, profitability, order status, payment methods, fulfilment methods and geographic performance. It is designed to help management understand business performance, identify trends and make informed decisions using the available sales data.

## 2. Dataset
The dataset 'Amazon Sales Data India' contains 10,000 rows with 13 original columns ranging from 1 January 2024 to 30 August 2026. The dataset includes order details, dates, product categories, product names, quantities, unit prices, discounts, sales, profit, payment methods, fulfilment methods, order statuses and shipping states.
The project brief required analysis of:
- Overall sales and profit performance.
- Category-wise and product-wise performance.
- Order status, returns and cancellations.
- Payment methods, fulfilment methods and geographic performance.
  
## 3. Data preparation

- Checks done: Checked for missing values, duplicate records and duplicate Order ID's, incorrect data types, and any unusual or invalid values
- Fields I created: Created Coverted_Order_Date to get a valid date format of the originally given text-based date field to support monthly and yearly analysis
- How I treated cancelled and returned orders: Cancelled and returned orders were retained in the dataset and analyzed separately using the Order_Status field. They were included in the overall order count and used to calculate cancellation and return rates. No assumptions were made about actual revenue loss because detailed refund and recovery information was not available and no data was deleted/removed.

## 4. KPI definitions
- Total Sales = Sum of all Total_Sales_INR values.
- Profit Margin % = (Total Profit ÷ Total Sales) × 100.
- Total Profit = Sum of all Profit_INR values.
- Total Orders = Count of unique Order IDs.
- Total Units Sold = Sum of all Quantity values.
- Average Order Value = Total Sales ÷ Total Orders.
- Return Rate % = (Number of Returned Orders ÷ Total Orders) × 100.
- Cancellation rate % = (Number of Cancelled Orders ÷ Total Orders) × 100.

## 5. Dashboard preview
![amazon-india-sales-dashboard](screenshots/Amazon_Sales_Dashboard.png)
The dashboard includes KPI cards, charts and a year-based timeline to explore business performance across the reporting period.

## 6. Key findings
1. Overall performance: Total sales reached approximately ₹15.58 crore, generating ₹3.32 crore in profit with a profit margin of 21.29%.
2. Category and product performance: Electronics & Mobiles was the leading category, contributing approximately ₹12.36 crore in sales. Laptop Backpack was the highest-selling product, generating approximately ₹2.65 crore.
3. Order status: Out of 10,000 orders, 8,147 were delivered. The overall return rate was 4.85%, while the cancellation rate was 5%.
4. Payment performance: UPI contributed approximately 50.4% of total sales, making it the leading payment method.
5. Geographic performance: Maharashtra recorded the highest state-wise sales, amounting to approximately ₹2.96 crore.

## 7. Recommendations
1. Improve order management: Review the reasons behind returns and cancellations, particularly in categories with relatively higher rates, to identify opportunities to improve order fulfilment and customer experience.
2. Focus on strong-performing categories and products: Monitor demand for Electronics & Mobiles and high-selling products such as Laptop Backpack to support inventory and product planning.
3. Strengthen regional analysis: Study the sales performance of leading states such as Maharashtra, Karnataka and Delhi to understand regional demand and identify opportunities in other markets.

## 8. How to use the dashboard
- Open the Excel workbook in the dashboard/ folder.
- Navigate to the Dashboard sheet.
- Use the Select Year timeline to filter the dashboard.
- Select 2024, 2025 or 2026 to view the corresponding performance.
- The KPI cards and connected charts update based on the selected year.
- Clear the timeline selection to view the overall reporting period.

## 9. Limitations
- The analysis is based only on the dataset provided and does not include external market or competitor information.
- Detailed refund, return-cost and cancellation-cost data were not available; therefore, actual revenue losses from returns and cancellations could not be determined.
- The 2026 data covers January to August only, whereas 2024 and 2025 contain full-year data. Therefore, direct full-year comparisons may not be appropriate.
