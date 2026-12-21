# Sales & Revenue Analysis Dashboard | Power BI

## Project Overview

The Sales & Revenue Analysis Dashboard is an end-to-end Business Intelligence project developed using Microsoft Power BI to analyze retail sales transactions, revenue trends, product performance, profitability, customer purchasing behaviour and regional sales distribution.

This project transforms raw sales data into meaningful and actionable business insights through data cleaning, data transformation, DAX calculations and interactive data visualizations. The dashboard enables users to monitor key performance indicators, identify top-performing products, evaluate sales performance and support data-driven business decisions.

The project contains 50,000 synthetic sales transaction records covering multiple product categories, customer segments, geographical locations and sales channels in India.

## Project Objectives

- Analyze overall sales, revenue and profitability.
- Monitor important business Key Performance Indicators (KPIs).
- Identify top-performing products and product categories.
- Analyze monthly and yearly revenue trends.
- Evaluate the relationship between discounts and profit margins.
- Compare online and offline sales performance.
- Analyze customer segments and purchasing behaviour.
- Identify high-performing states and cities.
- Develop interactive dashboards to support business decision-making.

## Project Specifications

| Component | Description |
|---|---|
| Project Domain | Retail and E-commerce |
| Visualization Tool | Microsoft Power BI |
| Total Records | 50,000 |
| Original Columns | 18 |
| Analysis Period | January 2024 – December 2025 |
| Dashboard Pages | 4 |
| DAX Measures | 13 |
| KPI Cards | 18 |
| Analytical Visuals | 16 |
| Interactive Slicers | 16 |
| Dataset Format | CSV |
| Currency | INR |
| Data Cleaning | Power Query |

## Tools and Technologies Used

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV
- Data Visualization
- Business Intelligence
- GitHub

## Dataset Description

The dataset contains 50,000 synthetic retail transaction records designed to represent sales activities across multiple product categories, customer segments, geographical locations and sales channels.

The dataset includes transaction details, product information, customer identifiers, pricing, discounts, quantities, payment methods and geographical information.

Each transaction record represents an individual product line within a customer order.

### Dataset Columns

| Column Name | Description |
|---|---|
| Transaction_ID | Unique transaction identifier |
| Order_ID | Unique customer order identifier |
| Order_Date | Date of purchase |
| Customer_ID | Customer identification number |
| Customer_Name | Synthetic customer name |
| Customer_Segment | Customer classification |
| Product_ID | Unique product identifier |
| Product_Name | Name of the purchased product |
| Category | Main product category |
| Sub_Category | Product subcategory |
| Quantity | Number of units purchased |
| Unit_Price | Selling price per unit |
| Unit_Cost | Product cost per unit |
| Discount_Percent | Discount percentage |
| State | Customer state |
| City | Customer city |
| Sales_Channel | Online or offline sales |
| Payment_Method | Payment method used |

## Data Cleaning and Transformation

Power Query was used to prepare and transform the dataset for accurate and reliable business analysis.

The data preparation process included:

- Importing the CSV dataset into Power BI.
- Assigning appropriate data types.
- Validating missing and inconsistent values.
- Checking and removing duplicate transaction IDs where necessary.
- Standardizing text values and column formats.
- Validating quantity, price, cost and discount values.
- Transforming date-related information.
- Creating Year, Month, Quarter and Month Sort columns.
- Preparing the dataset for interactive dashboard development.

## Key Performance Indicators (KPIs)

| KPI | Value |
|---|---:|
| Total Transaction Records | 50,000 |
| Gross Sales | ₹26.92 Crore |
| Total Revenue | ₹24.61 Crore |
| Total Product Cost | ₹18.13 Crore |
| Gross Profit | ₹6.48 Crore |
| Profit Margin | 26.31% |
| Total Orders | 32,863 |
| Total Units Sold | 1,17,343 |
| Total Customers | 7,408 |
| Average Order Value | ₹7,488.32 |

## Dashboard Overview

The Power BI report consists of four interactive dashboard pages, each designed to provide insights into specific aspects of business performance.

### Page 1 – Executive Overview

The Executive Overview dashboard provides a comprehensive summary of overall business performance. It enables users to monitor important sales and profitability metrics and understand the financial performance of the business.

**KPI Cards:**

- Gross Sales
- Total Revenue
- Gross Profit
- Total Orders
- Total Units Sold
- Profit Margin

**Visualizations:**

- Monthly Revenue Trend
- Revenue by Category
- Sales Channel Distribution
- Revenue vs Gross Profit

**Interactive Slicers:**

- Year
- Month
- Category
- Sales Channel

### Page 2 – Product & Category Performance

This dashboard focuses on identifying the highest-performing products and categories based on revenue, profitability and units sold.

It helps users understand product demand, identify profitable product categories and evaluate individual product performance.

**KPI Cards:**

- Total Revenue
- Gross Profit
- Total Units Sold
- Average Order Value

**Visualizations:**

- Top 10 Products by Revenue
- Gross Profit by Category
- Revenue by Subcategory
- Product Performance Detail

**Interactive Slicers:**

- Year
- Category
- Subcategory
- Product Name

### Page 3 – Revenue & Profitability Analysis

The Revenue and Profitability dashboard evaluates financial performance by comparing revenue, product costs, gross profits and discount percentages.

This page helps identify profitable business segments and understand the relationship between discount strategies and profitability.

**KPI Cards:**

- Total Revenue
- Total Cost
- Gross Profit
- Profit Margin

**Visualizations:**

- Monthly Revenue and Gross Profit Trend
- Revenue vs Cost by Category
- Discount vs Profit Margin
- Gross Profit by Category

**Interactive Slicers:**

- Year
- Quarter
- Category
- Sales Channel

### Page 4 – Customer & Regional Analysis

The Customer and Regional Analysis dashboard examines customer purchasing patterns, geographical revenue distribution and payment preferences.

It helps identify high-performing locations, valuable customer segments and regional sales opportunities.

**KPI Cards:**

- Total Customers
- Total Orders
- Average Order Value
- Total Revenue

**Visualizations:**

- Revenue by State
- Top 10 Cities by Revenue
- Revenue by Customer Segment
- Orders by Payment Method

**Interactive Slicers:**

- Year
- State
- City
- Customer Segment

## DAX Measures

DAX was used to develop dynamic calculations and business performance indicators that respond automatically to dashboard filters and slicers.

### Gross Sales

```dax
Gross Sales =
SUMX(Sales, Sales[Quantity] * Sales[Unit_Price])
```

### Total Revenue

```dax
Total Revenue =
SUMX(
    Sales,
    Sales[Quantity] * Sales[Unit_Price] *
    (1 - Sales[Discount_Percent] / 100)
)
```

### Total Cost

```dax
Total Cost =
SUMX(Sales, Sales[Quantity] * Sales[Unit_Cost])
```

### Gross Profit

```dax
Gross Profit =
[Total Revenue] - [Total Cost]
```

### Profit Margin

```dax
Profit Margin =
DIVIDE([Gross Profit], [Total Revenue], 0)
```

### Total Orders

```dax
Total Orders =
DISTINCTCOUNT(Sales[Order_ID])
```

### Total Units Sold

```dax
Total Units Sold =
SUM(Sales[Quantity])
```

### Total Customers

```dax
Total Customers =
DISTINCTCOUNT(Sales[Customer_ID])
```

### Average Order Value

```dax
Average Order Value =
DIVIDE([Total Revenue], [Total Orders], 0)
```

## Key Business Insights

- The business generated approximately ₹24.61 crore in net revenue and ₹6.48 crore in gross profit, maintaining a gross profit margin of 26.31%.
- Revenue increased by approximately 14.25% from 2024 to 2025.
- Electronics emerged as the highest-revenue product category, generating approximately ₹10.19 crore.
- Laptop was identified as the highest-revenue individual product, generating approximately ₹6.87 crore.
- October 2025 recorded the highest monthly revenue of approximately ₹1.42 crore.
- Online sales contributed approximately 61.9% of total net revenue.
- Tamil Nadu emerged as the highest-revenue state.
- Bengaluru recorded the highest revenue among individual cities.
- Retail customers contributed approximately 71.8% of total net revenue.
- UPI generated the highest revenue among the available payment methods.

## Business Recommendations

- Focus inventory and marketing strategies on high-performing products and categories.
- Improve seasonal planning to maximize sales during peak revenue periods.
- Optimize discount strategies to protect profit margins.
- Strengthen online sales channels while evaluating offline performance.
- Develop targeted marketing strategies for different customer segments.
- Identify opportunities to improve sales in underperforming geographical locations.
- Continuously monitor revenue, product costs and profitability through interactive dashboards.

## Dashboard Features

- Professional and interactive dashboard design
- Dynamic KPI cards
- Multiple analytical dashboard pages
- Interactive slicers and filters
- Cross-filtering between visualizations
- Dynamic DAX calculations
- Monthly and yearly trend analysis
- Product performance ranking
- Customer segmentation
- Regional sales analysis
- Revenue and profitability comparison
- Business insight generation

## Repository Contents

- Power BI Dashboard (.pbix or .pbip)
- Sales Transaction Dataset (.csv)
- Dashboard Screenshots
- README Documentation

## How to Use the Project

1. Download the project files from this repository.
2. Open the Power BI report using Microsoft Power BI Desktop.
3. Click Refresh if the data has not loaded.
4. Navigate through the four dashboard pages.
5. Use the interactive slicers to customize the analysis.
6. Explore the charts and KPI cards to identify business insights.

## Learning Outcomes

Through this project, I developed practical knowledge and experience in:

- Data cleaning and transformation
- Power Query
- DAX calculations
- Business Intelligence
- KPI development and tracking
- Interactive dashboard development
- Sales and financial analysis
- Customer segmentation
- Data visualization and storytelling
- Business insight generation
- Data-driven decision-making

## Data Disclaimer

The dataset used in this project is synthetic and was created for educational purposes, internship practice and portfolio demonstration. The analytical results do not represent the actual financial performance of any real organization.

## Conclusion

The Sales & Revenue Analysis Dashboard successfully demonstrates the application of Microsoft Power BI, Power Query and DAX in transforming raw transactional data into meaningful business insights.

Through interactive visualizations, dynamic KPI calculations and comprehensive sales analysis, the dashboard provides a structured understanding of revenue performance, product profitability, customer behaviour and regional sales trends.

This project highlights practical data analytics and Business Intelligence skills, demonstrating the ability to develop professional dashboards and communicate analytical findings that support data-driven business decisions.

## Author

Data Analyst | Business Intelligence Enthusiast

Skills: Power BI | SQL | Python | Excel | Tableau | Data Analytics
