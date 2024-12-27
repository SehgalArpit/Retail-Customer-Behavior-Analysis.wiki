Welcome to the Retail-Customer-Behavior-Analysis wiki!

# Retail Customer Behavior Analysis

## Overview

The **Retail Customer Behavior Analysis** project aims to provide insights into customer behavior, sales trends, and product performance in a retail store. By analyzing transactional data, customer demographics, and product category information, this project helps businesses optimize inventory, sales strategies, and customer engagement.

The analysis is based on **SQL queries** designed to answer critical business questions, such as customer preferences, sales patterns, and return trends. It is helpful for businesses seeking to improve operational efficiency and customer satisfaction.

## Business Problem

The retail industry often struggles to make data-driven decisions about inventory management, marketing, and customer relationships. This project addresses these challenges by analyzing key areas such as:

- **Customer Demographics**: Understanding customer segments based on factors such as age, gender, and location.
- **Sales Trends**: Identifying which products and categories are performing best.
- **Returns Analysis**: Analyzing which products are most frequently returned and why.
- **Store Performance**: Measuring store performance by comparing sales and quantities across different store types.

By analyzing this data, retailers can make informed decisions that optimize sales, customer retention, and inventory management.

---

## Data Tables

The project uses three main tables: **Customer**, **Transactions**, and **Product Category Information**. Below is a breakdown of these tables:

### 1. **Customer Table**

Contains demographic information for each customer.

| Column      | Description                                  |
|-------------|----------------------------------------------|
| `customer_Id` | Unique identifier for the customer         |
| `DOB`        | Date of Birth of the customer               |
| `Gender`     | Gender of the customer (e.g., Male, Female) |
| `city_code`  | Code representing the customer's city       |

### 2. **Transactions Table**

Contains details of customer transactions.

| Column         | Description                                     |
|----------------|-------------------------------------------------|
| `transaction_id` | Unique identifier for the transaction         |
| `cust_id`      | Foreign key linking to the **Customer** table   |
| `tran_date`    | Date of the transaction                         |
| `prod_subcat_code` | Code representing the product sub-category  |
| `prod_cat_code`  | Code representing the product category       |
| `Qty`          | Quantity of items purchased                    |
| `Rate`         | Price per item                                  |
| `Tax`          | Tax applied on the transaction                  |
| `total_amt`    | Total transaction amount (including taxes)      |
| `Store_type`   | Type of store where the transaction occurred    |

### 3. **Product Category Info Table**

Contains information about product categories and sub-categories.

| Column           | Description                               |
|------------------|-------------------------------------------|
| `prod_cat_code`  | Unique code for the product category      |
| `prod_cat`       | Name of the product category              |
| `prod_sub_cat_code` | Code representing the product sub-category |
| `prod_subcat`    | Name of the product sub-category          |

---

## SQL Queries

This section includes several SQL queries that can help answer business questions related to the retail store's operations.

### **Sample Query**

This query counts the number of rows in each of the three tables:

```sql
SELECT 
    (SELECT COUNT(*) FROM Customer) AS Customer_Count,
    (SELECT COUNT(*) FROM Transactions) AS Transaction_Count,
    (SELECT COUNT(*) FROM ProductCategory) AS ProductCategory_Count;

---

# Setup & Installation

## Prerequisites

- A **relational database management system** (e.g., SQL Server, MySQL, PostgreSQL).
- **Dataset**: The dataset containing customer, transaction, and product category information should be available in your database.

## Installation Steps

### Clone the Repository:
```bash
git clone https://github.com/SehgalArpit/Retail-Customer-Behavior-Analysis.git

---

### How to use the above code:

1. **Copy the above Markdown code** to a file called `README.md` or `index.md`.
2. **Create a Wiki Page** in your GitHub repository by navigating to the Wiki section and then creating a new page with the Markdown content.
3. The content will be displayed in a readable format on GitHub, providing the structure and details for setting up, using, and contributing to the project.

This **structured, well-formatted Wiki** will help any users visiting your repository to understand the project setup, data schema, SQL queries, and more! Let me know if you need any adjustments.

