# 📊 Sales Analytics Dashboard – Power BI

## 📌 Project Overview

This project is an interactive Sales Analytics Dashboard created using Microsoft Power BI.

The dashboard analyzes sales performance, customer behavior, product performance, geographical sales distribution, and delivery performance.

The project uses three related datasets:

* Orders
* Products
* Customers

The goal is to transform raw sales data into meaningful business insights using data cleaning, data modeling, DAX calculations, and interactive Power BI visualizations.

---

## 🎯 Objectives

* Analyze overall sales performance
* Track revenue and order trends
* Identify top-performing products
* Analyze sales by category and occasion
* Understand customer distribution
* Analyze geographical sales performance
* Monitor delivery performance
* Build interactive business KPIs
* Provide actionable insights through data visualization

---

## 🗂️ Dataset

### Orders

Contains transactional information such as:

* Order ID
* Customer ID
* Product ID
* Order Date
* Delivery Date
* Quantity

### Products

Contains product-related information such as:

* Product ID
* Product Name
* Category
* Occasion
* Price

### Customers

Contains customer information such as:

* Customer ID
* Customer Name
* Gender
* City

---

## 🔧 Tools & Technologies

* Microsoft Power BI
* Power Query
* DAX
* Data Modeling
* CSV
* Data Visualization

---

## 🧹 Data Preparation

The data was prepared using Power Query.

Main data preparation steps included:

* Removing unnecessary columns
* Checking missing values
* Correcting data types
* Formatting date columns
* Creating relationships between tables
* Creating delivery duration
* Preparing data for analysis

---

## 🔗 Data Model

The project uses a relational data model connecting:

```text
Customers
    │
    │ Customer ID
    ▼
Orders
    │
    │ Product ID
    ▼
Products
```

A separate Calendar table was also created for time-based analysis.

---

## 📐 Important DAX Measures

### Revenue

```DAX
Revenue =
SUMX(
    Orders,
    Orders[Quantity] *
    RELATED(Products[Price (INR)])
)
```

### Total Orders

```DAX
Total Orders =
COUNT(Orders[Order_ID])
```

### Total Customers

```DAX
Customers =
DISTINCTCOUNT(Orders[Customer_ID])
```

### Quantity Sold

```DAX
Quantity Sold =
SUM(Orders[Quantity])
```

### Average Order Value

```DAX
Average Order =
DIVIDE(
    [Revenue],
    [Total Orders]
)
```

### Average Delivery Days

```DAX
Avg Delivery =
AVERAGE(Orders[Delivery Days])
```

---

## 📊 Dashboard Features

### KPI Cards

* Total Revenue
* Total Orders
* Total Customers
* Quantity Sold
* Average Order Value

### Visualizations

* Monthly Revenue Trend
* Sales by Category
* Revenue by Occasion
* Top 10 Products
* Sales by City
* Customer Gender Distribution
* Top Customers
* Delivery Performance
* Payment Mode Analysis
* Order Status Analysis

### Interactive Features

* Date filter
* Category filter
* Occasion filter
* Gender filter
* City filter
* Top-N analysis
* Interactive charts
* Conditional formatting
* Tooltips

---

## 💡 Key Business Questions

The dashboard helps answer questions such as:

1. How much revenue was generated?
2. Which products generate the most revenue?
3. Which category performs best?
4. Which occasions generate the highest sales?
5. Which cities contribute the most revenue?
6. Who are the highest-value customers?
7. What is the average order value?
8. How long does delivery take on average?
9. Which payment modes are most commonly used?
10. What percentage of orders are successfully delivered?

---

## 📈 Business Insights

The dashboard can be used to identify:

* High-performing products
* High-value customers
* Strong-performing categories
* Important sales occasions
* Geographical sales opportunities
* Customer purchasing patterns
* Delivery performance
* Areas requiring business improvement

---

## 📸 Dashboard Preview

![Sales Analytics Dashboard](Dashboard/Dashboard%20Screenshot.png)

---

## 📁 Project Structure

```text
Sales-Analytics-PowerBI/
│
├── Dashboard/
│   ├── Sales Analytics Dashboard.pbix
│   └── Dashboard Screenshot.png
│
├── Dataset/
│   ├── orders.csv
│   ├── products.csv
│   └── customers.csv
│
├── Documentation/
│   └── Project Documentation.pdf
│
└── README.md
```

---

## 🚀 Skills Demonstrated

* Data Cleaning
* Data Transformation
* Data Modeling
* DAX
* KPI Development
* Business Intelligence
* Data Visualization
* Exploratory Data Analysis
* Time-Series Analysis
* Customer Analysis
* Product Analysis
* Interactive Dashboard Design

---

## 👨‍💻 Project Purpose

This project was developed as a portfolio project to demonstrate practical Power BI, data analysis, and business intelligence skills.

---

## ⭐ Conclusion

The Sales Analytics Dashboard transforms raw transactional data into an interactive analytical solution that helps users understand sales performance, customers, products, geography, and operational performance.
