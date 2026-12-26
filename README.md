# AMAZON SALES PERFORMANCE ANALYSIS

### Excel Case Study Documentation

## 1. Introduction

E-commerce businesses rely on data-driven decision-making to optimize sales, manage inventory, and improve customer engagement.

This project focuses on analyzing Amazon order-level sales data using Microsoft Excel. The objective is to extract meaningful insights related to product performance, revenue trends, customer purchasing patterns, payment methods, and order status distribution.

The entire project is performed using Microsoft Excel, covering data loading, data cleaning, preprocessing, analysis using PivotTables, data visualization, and interactive dashboard development.

## 2. Business Problem Statement

An Amazon seller has provided order-level sales data and wants to understand the overall sales performance of the business.

The seller wants answers to the following business questions:

- Which products generate the highest total sales?
- Which product categories perform best?
- Which customer locations show strong or weak sales performance?
- Which payment methods are used most frequently?
- What percentage of orders are completed, cancelled, or pending?
- Who are the highest-spending customers?
- How do sales vary across different months?

The main objective is to analyze the available data and develop an interactive Excel dashboard that provides meaningful insights to support business decision-making.

## 3. Project Objectives

The main objectives of this project are:

1. Load and understand the structure of the Amazon sales dataset.
2. Clean and preprocess the data to ensure accuracy and consistency.
3. Create calculated columns for additional analysis.
4. Perform descriptive and comparative analysis using PivotTables.
5. Analyze product, category, customer location, and payment performance.
6. Develop an interactive Excel dashboard with important KPIs.
7. Present meaningful business insights and recommendations based on the analysis.

## 4. Dataset Description

**Dataset:** amazon_sales_data 2025.csv

The dataset contains 250 order records and 11 original columns.

The date range covers February 2025 to April 2025.

### Dataset Columns

| Column Name       | Description                          |
| ----------------- | ------------------------------------ |
| Order ID          | Unique identifier for each order     |
| Date              | Date of the order                    |
| Product           | Name of the purchased product        |
| Category          | Product category                     |
| Price             | Price per unit                       |
| Quantity          | Number of units ordered              |
| Total Sales       | Total order value (Price × Quantity) |
| Customer Name     | Name of the customer                 |
| Customer Location | City or location of the customer     |
| Payment Method    | Payment method used                  |
| Status            | Current order status                 |

## 5. Methodology

### 5.1 Data Loading

The dataset was imported into Microsoft Excel using the Data tab and the From Text/CSV option.

The data was loaded into an Excel worksheet, and the original dataset was preserved separately.

The dataset structure, column names, data types, and formatting were examined before starting the cleaning process.

### 5.2 Data Cleaning

Data cleaning was performed to ensure the accuracy and consistency of the dataset.

The following steps were considered:

- Checked for duplicate records.
- Checked for missing or blank values.
- Verified date formatting.
- Ensured Price, Quantity, and Total Sales were in numeric format.
- Checked text consistency in Product, Category, Customer Name, and Customer Location.
- Validated the Total Sales calculation.

**Data Validation:**

The Total Sales column was verified using the formula:

Total Sales = Price × Quantity

An Excel formula was used to compare the calculated amount with the existing Total Sales value.

The supplied dataset contained no missing values or duplicate rows, and all 250 records passed the Total Sales validation.

### 5.3 Data Preprocessing

Additional calculated columns were created to support further analysis.

Since the dataset already contains Total Sales, no additional Revenue column was required.

The following calculated columns were considered:

**1. Month**

The Month column was created to analyze sales performance across different months.

Excel Formula:

\=TEXT(B2,"MMM")

**2. Day of Week**

The Day of Week column was created to identify the weekday on which each order was placed.

Excel Formula:

\=TEXT(B2,"dddd")

### 5.4 Data Analysis Using PivotTables

PivotTables were created to summarize the dataset and answer the business questions.

The following analyses were performed:

**1. Category-wise Sales Analysis**

- Category was placed in Rows.
- Total Sales was placed in Values.
- Sum of Total Sales was used to identify the highest-performing category.

**2. Product-wise Sales Analysis**

- Product was placed in Rows.
- Total Sales was placed in Values.
- Sales were sorted from largest to smallest to identify the best-performing products.

**3. City-wise Sales Analysis**

- Customer Location was placed in Rows.
- Total Sales was placed in Values.
- The analysis identified locations contributing the highest sales.

**4. Payment Method Analysis**

- Payment Method was placed in Rows.
- Order ID was placed in Values.
- Count of Order ID was used to identify the most frequently used payment method.

**5. Order Status Analysis**

- Status was placed in Rows.
- Order ID was placed in Values.
- Count of Order ID and percentage of grand total were used to understand the order distribution.

**6. Top Customers Analysis**

- Customer Name was placed in Rows.
- Total Sales was placed in Values.
- Sales were sorted in descending order to identify high-spending customers.

### 5.5 Dashboard Development

An interactive Excel dashboard was developed to present the major findings in a simple and understandable format.

The dashboard includes the following KPI cards:

- Total Sales
- Total Orders
- Average Order Value
- Completed Orders

The following charts were included:

- Total Sales by Category
- Total Sales by Product
- Sales by Customer Location
- Payment Method Distribution
- Order Status Distribution

**Interactive Filters (Slicers):**

The following slicers were included:

- Category
- Customer Location
- Status
- Month

These slicers allow users to filter the dashboard and explore different aspects of sales performance.

## 6. Insights and Findings

The following findings were identified from the supplied dataset.

### 6.1 Overall Sales Performance

- Total recorded sales: 243,845
- Total orders: 250
- Average order value: 975.38

The dataset contains 250 order records across multiple product categories and customer locations.

### 6.2 Category-wise Sales Performance

The category-wise analysis identified the following results:

| Category        | Total Sales |
| --------------- | ----------: |
| Electronics     |     129,950 |
| Home Appliances |     105,000 |
| Footwear        |       4,320 |
| Clothing        |       3,540 |
| Books           |       1,035 |

**Finding:**

Electronics generated the highest recorded sales, followed by Home Appliances.

Books generated the lowest recorded sales among the categories.

### 6.3 Product-wise Sales Performance

The product-wise analysis identified the following top-performing products:

| Product         | Total Sales |
| --------------- | ----------: |
| Refrigerator    |      78,000 |
| Laptop          |      58,400 |
| Smartphone      |      48,500 |
| Washing Machine |      27,000 |
| Smartwatch      |      15,750 |

**Finding:**

Refrigerators generated the highest recorded sales, followed by Laptops and Smartphones.

### 6.4 Customer Location Analysis

The location-wise analysis identified the following results:

| Customer Location | Total Sales |
| ----------------- | ----------: |
| Miami             |      31,700 |
| Denver            |      29,785 |
| Houston           |      28,390 |
| Dallas            |      27,145 |
| Seattle           |      26,890 |
| Boston            |      26,170 |
| Chicago           |      20,810 |
| New York          |      18,940 |
| Los Angeles       |      17,820 |
| San Francisco     |      16,195 |

**Finding:**

Miami recorded the highest sales among the customer locations, while San Francisco recorded the lowest.

### 6.5 Payment Method Analysis

| Payment Method | Number of Orders |
| -------------- | ---------------: |
| PayPal         |               60 |
| Credit Card    |               54 |
| Debit Card     |               53 |
| Gift Card      |               42 |
| Amazon Pay     |               41 |

**Finding:**

PayPal was the most frequently used payment method, while Amazon Pay was the least frequently used.

### 6.6 Order Status Analysis

The order status distribution is as follows:

| Status    | Order Count | Percentage |
| --------- | ----------: | ---------: |
| Completed |          88 |      35.2% |
| Pending   |          85 |      34.0% |
| Cancelled |          77 |      30.8% |
| Total     |         250 |       100% |

**Finding:**

Completed orders account for 35.2% of all orders.

Pending orders account for 34%, while cancelled orders account for 30.8%.

The seller should investigate pending orders and cancellation patterns to identify possible operational issues.

## 7. Business Recommendations

Based on the analysis, the following recommendations can be considered:

1. **Inventory Management:** Maintain sufficient stock for high-performing products such as Refrigerators, Laptops, and Smartphones.

2. **Category Performance:** Focus on maintaining strong performance in Electronics and Home Appliances while reviewing the performance of lower-selling categories.

3. **Order Management:** Investigate pending orders to understand possible delays in payment confirmation or order processing.

4. **Cancellation Analysis:** Examine cancellation patterns across products, customer locations, and payment methods to identify areas for improvement.

5. **Customer Analysis:** Identify high-spending customers and study their purchasing patterns to improve customer engagement.

6. **Payment Methods:** Monitor payment method preferences and ensure convenient payment options are available.

These recommendations are based on observed patterns. Additional information would be required to confirm the reasons behind the results.

## 8. Limitations

The project has the following limitations:

- The dataset contains only 250 order records.
- The dataset covers February to April 2025 rather than one complete month.
- The dataset does not contain Profit or Cost Price information.
- Currency is not explicitly specified in the dataset.
- The Status column contains Completed, Cancelled, and Pending rather than Delivered, Cancelled, and Pending.
- Total Sales represents the sum of recorded order values across all statuses. It should not automatically be considered realized revenue because pending and cancelled orders are included.
- The available data is insufficient to calculate profit margins or detailed operational costs.

## 9. Project Deliverables

The following deliverables are included in the project:

- Original raw dataset.
- Cleaned dataset.
- Excel workbook containing data analysis.
- PivotTables and PivotCharts.
- Interactive Excel dashboard.
- Project documentation.
- Dashboard screenshot for portfolio presentation.

## 10. Conclusion

The Amazon Sales Performance Analysis project demonstrates how Microsoft Excel can be used to analyze order-level sales data and generate meaningful business insights.

The project involved data loading, cleaning, preprocessing, validation, PivotTable analysis, data visualization, and interactive dashboard development.

The analysis helped identify high-performing product categories, top-selling products, customer location performance, payment method preferences, and order status distribution.

The interactive dashboard provides a convenient way to explore sales performance using KPI cards, charts, and slicers.

Overall, this project strengthened practical skills in Microsoft Excel, data cleaning, data analysis, data visualization, and business reporting.

It also demonstrates how data-driven insights can support business decision-making.

## 11. Tools and Technologies Used

- Microsoft Excel
- Excel Formulas
- Excel Tables
- PivotTables
- PivotCharts
- Slicers
- Data Cleaning
- Data Validation
- Data Visualization
- Dashboard Development
