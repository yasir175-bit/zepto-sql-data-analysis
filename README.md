# Zepto SQL Data Analysis

A SQL-based data analytics project using **PostgreSQL** to explore, clean, and analyze Zepto product data. The project focuses on product pricing, discounts, inventory, product categories, stock availability, and estimated revenue.

## 📌 Project Overview

This project demonstrates the use of **PostgreSQL and SQL** to perform exploratory data analysis and derive business insights from a Zepto product dataset.

The analysis covers:

* Product and category exploration
* Data quality checks
* Handling products with invalid prices
* Price conversion from paise to rupees
* Discount analysis
* Stock availability analysis
* Estimated category-wise revenue
* Price-per-gram analysis
* Product weight categorization
* Category-wise inventory weight analysis

The project is designed as a practical SQL Data Analytics project to demonstrate fundamental SQL skills and business-oriented data analysis.

---

## 🎯 Objectives

The main objectives of this project are:

1. Explore the structure and contents of the Zepto product dataset.
2. Identify missing and potentially invalid data.
3. Clean product pricing data.
4. Analyze product discounts and pricing.
5. Identify high-priced products that are out of stock.
6. Estimate potential revenue by product category.
7. Analyze product value using price per gram.
8. Categorize products based on their weight.
9. Analyze total inventory weight across categories.

---

## 🛠️ Technologies Used

* **Database:** PostgreSQL
* **SQL Environment:** pgAdmin 4
* **Language:** SQL
* **Data Analysis:** SQL Aggregations, Filtering, Grouping and Conditional Logic

---

## 📂 Dataset

The dataset contains information about Zepto products, including:

| Column                   | Description                                   |
| ------------------------ | --------------------------------------------- |
| `sku_id`                 | Unique identifier for each product SKU        |
| `category`               | Product category                              |
| `name`                   | Product name                                  |
| `mrp`                    | Maximum Retail Price                          |
| `discountPercent`        | Discount percentage                           |
| `availableQuantity`      | Available quantity of the product             |
| `discountedSellingPrice` | Selling price after discount                  |
| `weightInGms`            | Product weight in grams                       |
| `outOfStock`             | Indicates whether the product is out of stock |
| `quantity`               | Product quantity information                  |

---

## 🗄️ Database Structure

The project creates a PostgreSQL table named `zepto`.

```sql
CREATE TABLE zepto(
    sku_id SERIAL PRIMARY KEY,
    category VARCHAR(120),
    name VARCHAR(150) NOT NULL,
    mrp NUMERIC(8,2),
    discountPercent NUMERIC(5,2),
    availableQuantity INTEGER,
    discountedSellingPrice NUMERIC(8,2),
    weightInGms INTEGER,
    outOfStock BOOLEAN,
    quantity INTEGER
);
```

---

## 🔍 Data Exploration

The first stage of the project focuses on understanding the dataset.

### 1. Row Count

The total number of records in the table was calculated using `COUNT()`.

```sql
SELECT COUNT(*) FROM zepto;
```

### 2. Sample Data

The first 10 records were inspected to understand the structure and values in the dataset.

```sql
SELECT * FROM zepto
LIMIT 10;
```

### 3. Missing Value Analysis

Potential NULL values were checked across important columns such as product name, category, price, discount, quantity, and stock status.

```sql
SELECT * FROM zepto
WHERE name IS NULL
OR category IS NULL
OR mrp IS NULL
OR discountPercent IS NULL
OR discountedSellingPrice IS NULL
OR weightInGms IS NULL
OR availableQuantity IS NULL
OR outOfStock IS NULL
OR quantity IS NULL;
```

### 4. Product Categories

Distinct product categories were identified and sorted alphabetically.

```sql
SELECT DISTINCT category
FROM zepto
ORDER BY category;
```

### 5. Stock Availability

Products were grouped based on their stock status to compare in-stock and out-of-stock products.

```sql
SELECT outOfStock, COUNT(sku_id)
FROM zepto
GROUP BY outOfStock;
```

### 6. Duplicate Product Names

Products appearing under multiple SKUs were identified.

```sql
SELECT name, COUNT(sku_id) AS "Number of SKUs"
FROM zepto
GROUP BY name
HAVING COUNT(sku_id) > 1
ORDER BY COUNT(sku_id) DESC;
```

---

## 🧹 Data Cleaning

Before performing the main analysis, the dataset was checked and cleaned.

### Removing Products With Zero MRP

Products with an MRP of zero were identified and removed because they would not provide meaningful pricing information.

```sql
SELECT * FROM zepto
WHERE mrp = 0 OR discountedSellingPrice = 0;

DELETE FROM zepto
WHERE mrp = 0;
```

### Converting Paise to Rupees

The MRP and discounted selling price were converted from paise to rupees.

```sql
UPDATE zepto
SET mrp = mrp / 100.0,
    discountedSellingPrice = discountedSellingPrice / 100.0;
```

---

# 📊 Business Analysis

## Q1. Top 10 Best-Value Products Based on Discount

The top 10 products with the highest discount percentage were identified.

```sql
SELECT DISTINCT name, mrp, discountPercent
FROM zepto
ORDER BY discountPercent DESC
LIMIT 10;
```

**Purpose:** Identify products offering the highest percentage discounts.

---

## Q2. High-MRP Products That Are Out of Stock

Products with an MRP greater than ₹300 that are currently out of stock were identified.

```sql
SELECT DISTINCT name, mrp
FROM zepto
WHERE outOfStock = TRUE
AND mrp > 300
ORDER BY mrp DESC;
```

**Purpose:** Identify relatively expensive products that are unavailable and may represent potential inventory or demand issues.

---

## Q3. Estimated Revenue by Category

Estimated revenue was calculated for each category using the discounted selling price and available quantity.

```sql
SELECT category,
       SUM(discountedSellingPrice * availableQuantity) AS total_revenue
FROM zepto
GROUP BY category
ORDER BY total_revenue;
```

**Purpose:** Compare the potential revenue contribution of different product categories.

> **Note:** This represents an estimated inventory value/revenue potential based on available quantity, not actual historical sales revenue.

---

## Q4. Products With MRP Above ₹500 and Discount Below 10%

Products with relatively high MRP but low discounts were identified.

```sql
SELECT DISTINCT name, mrp, discountPercent
FROM zepto
WHERE mrp > 500
AND discountPercent < 10
ORDER BY mrp DESC, discountPercent DESC;
```

**Purpose:** Identify high-priced products where customers receive relatively small discounts.

---

## Q5. Top 5 Categories With the Highest Average Discount

The average discount percentage was calculated for each category and the top five categories were identified.

```sql
SELECT category,
       ROUND(AVG(discountPercent), 2) AS avg_discount
FROM zepto
GROUP BY category
ORDER BY avg_discount DESC
LIMIT 5;
```

**Purpose:** Determine which categories offer the most attractive average discounts.

---

## Q6. Price Per Gram Analysis

The price per gram was calculated for products weighing at least 100 grams.

```sql
SELECT DISTINCT name,
       weightInGms,
       discountedSellingPrice,
       ROUND(discountedSellingPrice / weightInGms, 2) AS price_per_gram
FROM zepto
WHERE weightInGms >= 100
ORDER BY price_per_gram;
```

**Purpose:** Compare products based on their price relative to their weight and identify potentially better-value products.

---

## Q7. Product Weight Categorization

Products were classified into three weight categories using a `CASE` expression.

| Weight           | Category |
| ---------------- | -------- |
| Less than 1,000g | Low      |
| 1,000g – 4,999g  | Medium   |
| 5,000g and above | Bulk     |

```sql
SELECT DISTINCT name,
       weightInGms,
       CASE
           WHEN weightInGms < 1000 THEN 'Low'
           WHEN weightInGms < 5000 THEN 'Medium'
           ELSE 'Bulk'
       END AS weight_category
FROM zepto;
```

**Purpose:** Segment products based on their package weight for inventory analysis.

---

## Q8. Total Inventory Weight by Category

The total inventory weight was calculated for each product category.

```sql
SELECT category,
       SUM(weightInGms * availableQuantity) AS total_weight
FROM zepto
GROUP BY category
ORDER BY total_weight;
```

**Purpose:** Understand which categories hold the greatest amount of physical inventory.

---

# 📈 Key SQL Concepts Demonstrated

This project demonstrates practical use of:

* `CREATE TABLE`
* `DROP TABLE IF EXISTS`
* `SELECT`
* `WHERE`
* `DISTINCT`
* `COUNT()`
* `SUM()`
* `AVG()`
* `ROUND()`
* `GROUP BY`
* `HAVING`
* `ORDER BY`
* `LIMIT`
* `CASE WHEN`
* `UPDATE`
* `DELETE`
* Boolean filtering
* Calculated columns
* Data cleaning
* Aggregation
* Conditional categorization

---

# 💡 Business Insights

The analysis can be used to answer practical business questions such as:

* Which products provide the highest discounts?
* Which expensive products are currently unavailable?
* Which categories have the highest estimated inventory value?
* Which categories offer the highest average discounts?
* Which products provide better value based on price per gram?
* How is inventory distributed across product categories?
* Which categories contain the largest physical inventory?

These insights could help support decisions related to **pricing, promotions, inventory management, and product assortment**.

---

# 📁 Project Structure

```text
Zepto-SQL-Data-Analysis/
│
├── README.md
│
├── sql/
│   └── zepto_analysis.sql
│
├── data/
│   └── zepto.csv
│
└── screenshots/
    ├── pgadmin_query.png
    └── query_results.png
```

> The `data` folder should only contain the dataset if you have permission to redistribute it.

---

# 🚀 How to Run the Project

### 1. Install PostgreSQL

Install PostgreSQL and pgAdmin 4.

### 2. Create a Database

Create a PostgreSQL database for the project.

### 3. Open the SQL Script

Open:

```text
sql/zepto_analysis.sql
```

in the pgAdmin Query Tool.

### 4. Load the Dataset

Import the Zepto dataset into the `zepto` table.

### 5. Execute the Queries

Run the SQL script in pgAdmin to perform the data exploration, cleaning, and analysis.

---

# 📌 Project Outcome

This project demonstrates how SQL can be used to transform raw e-commerce product data into useful business information through **data exploration, data cleaning, aggregation, segmentation, and analytical querying**.

It is intended as a portfolio project demonstrating foundational **Data Analyst and PostgreSQL skills**.

---

## 👤 Author

**Yasir**

Data Analytics | SQL | PostgreSQL | Python | Power BI

---

## ⭐ Future Improvements

Potential extensions to this project include:

* Building a Power BI dashboard using the cleaned dataset
* Adding more advanced SQL queries
* Creating category-level performance metrics
* Analyzing discount vs. price relationships
* Identifying products with unusually high or low prices
* Adding window functions such as `RANK()` and `ROW_NUMBER()`
* Creating views for frequently used analyses
* Automating data updates using Python
