 Data Analytics Project 2 – Exploratory Data Analysis (EDA)

 Project Overview

This project focuses on Exploratory Data Analysis (EDA) of an e-commerce sales dataset using Microsoft Excel.

The main objective is to analyze customer orders, product performance, payment methods, order statuses, and monthly sales trends to identify meaningful business insights through data analysis and visualization.

 Objectives

- Analyze and understand the e-commerce sales dataset.
- Perform data cleaning and data quality checks.
- Calculate descriptive statistical measures.
- Analyze product-wise sales and order distribution.
- Examine payment methods and order statuses.
- Identify monthly sales trends.
- Detect outliers using the Interquartile Range (IQR) method.
- Present findings through an Excel dashboard.

 Tools & Technologies Used

- Microsoft Excel
- Pivot Tables
- Excel Formulas
- Data Cleaning
- Statistical Analysis
- Charts and Data Visualization
- Exploratory Data Analysis (EDA)

 Project Structure
 - Data_Analytics_Project2_EDA.xlsx
 - README.md

 Dataset Description

The dataset contains **1,200 e-commerce order records** with 14 main attributes.

Important columns include:

- OrderID – Unique order identification.
- Date – Date of purchase.
- CustomerID – Customer identification.
- Product – Product purchased.
- Quantity – Number of items ordered.
- UnitPrice – Price per unit.
- PaymentMethod – Method used for payment.
- OrderStatus – Current order status.
- CouponCode – Discount coupon information.
- ReferralSource – Source through which customers reached the store.
- TotalPrice – Total order amount.

**Dataset Period:** January 2023 – June 2025.

 Analysis Performed

 1. Data Cleaning
- Standardized date formats.
- Checked duplicate Order IDs.
- Cleaned product names using TRIM and Proper Case.
- Formatted UnitPrice and TotalPrice to two decimal places.
- Replaced 309 blank CouponCode values with "No Coupon" as an assumption requiring validation.

 2. Descriptive Statistical Analysis

Calculated statistical measures such as:

- Mean
- Median
- Mode
- Standard Deviation
- Variance
- Minimum and Maximum
- Range
- Sum
- Count
- Skewness
- Kurtosis

 3. Order Status Analysis

Compared the number of orders across different statuses, including:
- Delivered
- Shipped
- Pending
- Cancelled
- Returned

 4. Payment Method Analysis

Analyzed the distribution of transactions across five payment methods.

 5. Product Distribution Analysis

Compared the number of orders for different products to identify the most and least frequently purchased products.

 6. Monthly Sales Trend

Analyzed monthly sales to identify high-performing and low-performing periods.

 7. Outlier Detection

Used the **Interquartile Range (IQR) method** to identify unusual values in the dataset.

 Key Insights

- **Total Records:** 1,200 orders.
- **Most Frequent Product:** Printer (181 orders).
- **Least Frequent Product:** Phone (156 orders).
- **Most Used Payment Method:** Online (258 transactions).
- **Highest Order Status Count:** Cancelled (250 orders).
- **Highest Monthly Sales:** June 2024 (₹68,068.54).
- **Outliers Identified:** 8 records using the IQR method.

 Dashboard

The Excel workbook includes a Charts Dashboard sheet and an EDA Observations sheet to present the analysis and summarize important business findings.

Business Value

This analysis helps an e-commerce business:

- Understand customer purchasing patterns.
- Identify popular products.
- Monitor order statuses.
- Understand payment preferences.
- Track monthly sales performance.
- Identify unusual data values.
- Make better data-driven business decisions.

 Conclusion

This project demonstrates how raw e-commerce data can be transformed into meaningful business insights using Exploratory Data Analysis.

By applying data cleaning techniques, statistical methods, and visualization in Microsoft Excel, the project provides a better understanding of sales performance, product distribution, and customer order patterns.

---

**Project Type:** Data Analytics | Exploratory Data Analysis (EDA)  
**Tool:** Microsoft Excel  
**Dataset Size:** 1,200 Records  
**Status:** Completed
