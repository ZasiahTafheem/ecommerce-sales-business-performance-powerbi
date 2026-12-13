![Power BI](https://img.shields.io/badge/PowerBI-yellow)
![Excel](https://img.shields.io/badge/Excel-green)
![DAX](https://img.shields.io/badge/DAX-blue)
![Portfolio](https://img.shields.io/badge/Portfolio-Project-orange)
## 📊 E-Commerce Sales & Business Performance Dashboard | Power BI

## 🎯 Business Problem

E-commerce businesses often struggle to monitor sales performance, profitability, product performance, and order fulfilment across multiple sales channels and markets.

This Power BI dashboard was developed to help business managers track key performance indicators (KPIs), analyse revenue and profitability trends, identify top- and low-performing products, monitor order cancellations and returns, and support data-driven decisions for business growth and operational improvement.

## 🖼️ Dashboard Preview

Dashboard 1: Executive Sales Overview


Dashboard 2: Product Performance & Order Insights


## ⚙️ Dashboard Features

- Interactive filters and slicers
- Financial and operational KPI monitoring
- Monthly revenue and profit trends
- Product and category performance analysis
- Customer segment and geographical analysis
- Sales platform performance comparison
- Order fulfilment and cancellation analysis
- Product return rate analysis

## 📌 Project Overview

This project presents two interactive Power BI dashboards designed to provide insights into e-commerce sales, profitability, product performance, and order management.

The dashboards enable users to:
- Monitor financial and operational KPIs.
- Analyse monthly revenue and profitability trends.
- Identify high- and low-performing products.
- Compare customer segments, countries, and sales platforms.
- Track delivered, pending, and cancelled orders.
- Evaluate product return rates across categories.

## 🔄 Project Workflow

1. Data Extraction

Imported transactional e-commerce data from Excel into Power BI.

2. Data Cleaning & Transformation

Checked for duplicate records, missing values, and inconsistent data.
Standardised data types, dates, and order statuses using Power Query.

3. Data Modelling

Organised data using a star-schema model.
Established relationships between fact and dimension tables.
Created a date dimension for time-based analysis.

4. DAX Calculations

Developed DAX measures to calculate financial and operational KPIs.

5. Data Visualisation

Developed two interactive dashboards with KPI cards, charts, tables, and dynamic slicers.

6. Business Analysis

Analysed dashboard results to identify key business insights and propose actionable recommendations.

## 📊 Key Performance Indicators (KPIs)

Dashboard 1: Executive Sales Overview

| KPI | Value |
|------|-------|
|💰 Total Revenue|	$1.22M |
|💰 Total Revenue	| $1.22M |
| 💵 Gross Profit | $321.69K|
| 📈 Profit Margin	| 26.46% |
|🛒 Total Orders |1.0K |
|💳 Average Order Value |$1.64K |

Dashboard 2: Product Performance & Order Insights
| KPI | Value |
|------|-------|
|📦 Delivered Orders| 893|
|🛍️ Total Units Sold| 4.82K|
|🔄 Return Rate	| 9.85%|
|❌ Cancellation Rate|	4.10%|

## 📈 Key Business Insights

1. Sales and Profitability
The business generated $1.22M in revenue and $321.69K in gross profit, achieving a 26.46% profit margin.
Monthly revenue fluctuated throughout the year, with September recording the highest sales and April the lowest.
Gross profit generally followed revenue trends, indicating a positive relationship between sales volume and absolute profitability.

3. Product and Category Performance
Electronics dominated revenue generation, contributing approximately $701K, or 57% of total revenue.
Headphones ($188K) and Laptops ($167K) were the highest revenue-generating products.
The five lowest-profit products belonged to the Books category, highlighting differences in product-level profit contributions.

5. Customer and Market Performance
Corporate customers generated the highest revenue ($391K), followed by Premium customers ($313K).
The United States generated the highest revenue among the five leading countries, while Japan recorded the highest gross profit.
Revenue was relatively evenly distributed across eBay (34.6%), Shopify (32.7%), and Amazon (32.7%).

7. Order Fulfilment
The business recorded approximately 1,000 orders, including 893 delivered orders.
Monthly order volumes fluctuated between 66 and 96 orders.
The cancellation rate was 4.10%, highlighting the importance of monitoring order fulfilment performance.

9. Product Returns
The overall return rate was 9.85%.
Home & Kitchen and Sports recorded the highest return rates, approximately 13.5%.
Fashion recorded the lowest return rate, approximately 5.5%, demonstrating differences in return behaviour across product categories.

## 🔍 Business Questions Answered

✅ How much revenue and gross profit does the business generate?

✅ Which months record the highest and lowest sales performance?

✅ Which product categories and individual products contribute most to revenue?

✅ Which customer segments and countries generate the highest revenue?

✅ How does revenue vary across sales platforms?

✅ Which products generate the lowest gross profit?

✅ How do delivered, pending, and cancelled orders vary monthly?

✅ Which product categories have the highest return rates?

## 💡 Business Recommendations
2. Optimise Product Performance
Prioritise inventory planning for high-revenue products such as Headphones and Laptops.
Evaluate the profitability and demand of low-performing products before making inventory decisions.
Monitor Electronics performance because of its substantial contribution to total revenue.
3. Strengthen Customer and Market Strategies
Explore customer retention strategies for Corporate and Premium segments.
Investigate opportunities in profitable geographical markets.
Evaluate platform-specific performance to improve marketing and sales allocation.
4. Improve Order Fulfilment
Monitor cancellation patterns and investigate potential operational issues.
Use monthly order trends to support inventory and fulfilment planning.
Track delivery performance to identify opportunities for operational improvement.
5. Reduce Product Returns
Prioritise return investigations for Home & Kitchen and Sports.
Examine product descriptions, quality, customer feedback, and return reasons.
Monitor category-level return rates to evaluate the effectiveness of corrective actions.

💡 Business Recommendations
- Improve Revenue and Profitability: Investigate low-performing sales months, optimise pricing strategies, and monitor profit margins.

- Optimise Product Performance: Prioritise inventory for high-revenue products and review low-profit products to improve profitability.

- Strengthen Customer and Market Strategies: Focus on high-value customer segments, profitable markets, and effective sales channels.

- Improve Order Fulfilment: Investigate cancellations, monitor delivery performance, and optimise inventory planning based on order trends.

- Reduce Product Returns: Investigate high return rates in Home & Kitchen and Sports, identify potential causes, and implement corrective measures.

## 🛠️ Skills Demonstrated

- Data Cleaning and Transformation
- Power Query
- Star Schema Data Modelling
- DAX Calculations
- KPI Development
- Interactive Data Visualisation
- Business Intelligence Reporting
- Data-Driven Recommendations

## 💻 Technology Stack

Microsoft Power BI | Excel | Power Query | DAX

## 🧮 Sample DAX Measures

Total Revenue
Gross Profit
Profit Margin (%)
Total Orders
Return Rate (%)
Cancellation Rate (%)


## 🗂️ Dataset Used

The project uses an e-commerce transactional dataset containing approximately 1,000 order records from 2026
(Source: vizspire). The dataset includes:

📦 Product Information: Product Name and Category
🧾 Sales Transactions: Order Date, Quantity, Revenue, and Profit
👥 Customer Information: Customer Segment
🌍 Geographical Information: Country
🛒 Sales Platforms: eBay, Shopify, and Amazon
🚚 Order Information: Delivery, Pending, and Cancellation Status
🔄 Product Returns and Refund Information

## 📁 Repository Structure

ecommerce-business-performance-powerbi/
│
├── README.md
│
├── data/
│   └── ecommerce_sales.xlsx
│
├── powerbi/
│   └── ecommerce_dashboard.pbix
│
├── screenshots/
│   ├── executive_sales_overview.png
│   ├── product_order_insights.png
│   └── data_model.png
│
└── documentation/
    └── dax_measures.md
