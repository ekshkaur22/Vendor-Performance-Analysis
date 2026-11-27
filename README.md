# Vendor Performance Analysis

## 📌 Project Overview

The **Vendor Performance Analysis** project focuses on analyzing vendor sales, purchases, inventory, and profitability to evaluate vendor performance and identify opportunities for business improvement.

The project uses Python, SQL, and Power BI to transform raw business data into meaningful insights. It helps understand vendor contributions, identify top and low-performing vendors, analyze profit margins, and evaluate inventory turnover.

## 🎯 Project Objectives

- Analyze overall vendor sales and purchase performance.
- Identify top-performing and low-performing vendors.
- Evaluate vendor-wise purchase and sales contributions.
- Analyze gross profit and profit margins.
- Examine inventory turnover and sales-to-purchase ratios.
- Identify vendors with high inventory levels and low sales.
- Generate actionable insights to support better business decisions.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data processing and analysis |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Jupyter Notebook | Data analysis and execution |
| MySQL | Database management and querying |
| SQL | Data extraction, aggregation and analysis |
| Power BI | Interactive dashboard and visualization |

## 📂 Dataset Description

The project uses multiple datasets containing information about vendor purchases, sales, pricing, and invoices.

The major datasets include:

- **Purchases:** Contains vendor purchase transaction details.
- **Sales:** Contains product sales and quantity information.
- **Purchase Prices:** Provides product-wise purchase pricing.
- **Vendor Invoice:** Contains freight and invoice-related information.

These datasets are combined and analyzed to develop a comprehensive understanding of vendor performance.

## 🔄 Project Workflow

### 1. Data Loading and Exploration – Python

- Imported datasets using Pandas.
- Explored dataset structures, dimensions, and data types.
- Examined missing values and duplicate records.
- Performed initial exploratory data analysis (EDA).

### 2. Data Cleaning and Processing – Python

- Handled missing and inconsistent values.
- Checked data quality and formatting.
- Processed datasets for further analysis.
- Prepared data for database integration.

### 3. Database Creation and SQL Analysis – MySQL

- Created a MySQL database named `vendor_performance`.
- Imported multiple CSV datasets into MySQL using Python and SQLAlchemy.
- Performed data extraction and aggregation using SQL queries.
- Used joins to combine information from multiple tables.
- Created a consolidated vendor sales summary table.

### 4. Vendor Performance Analysis

Analyzed important performance indicators, including:

- Total Purchase Quantity
- Total Purchase Dollars
- Total Sales Quantity
- Total Sales Dollars
- Gross Profit
- Profit Margin
- Freight Cost
- Stock Turnover
- Sales-to-Purchase Ratio

### 5. Dashboard Development – Power BI

- Connected the processed data to Power BI.
- Created interactive visualizations and dashboards.
- Presented vendor-wise sales and purchase performance.
- Analyzed profitability and inventory-related metrics.
- Highlighted key business insights through visual reports.

## 📊 Key Performance Indicators (KPIs)

| KPI | Description |
|---|---|
| Total Purchase | Overall purchasing expenditure |
| Total Sales | Revenue generated through sales |
| Gross Profit | Difference between sales and associated costs |
| Profit Margin | Percentage of profit earned |
| Freight Cost | Transportation expenses |
| Stock Turnover | Efficiency of inventory movement |
| Sales-to-Purchase Ratio | Relationship between sales and purchases |

## 💡 Key Business Insights

The analysis helps businesses:

- Identify vendors contributing the highest sales and profits.
- Recognize vendors with low profitability.
- Evaluate purchasing and sales patterns.
- Understand inventory movement and stock efficiency.
- Identify potential opportunities to reduce freight and purchasing costs.
- Make data-driven vendor selection and inventory management decisions.

## 📈 Project Outcome

This project demonstrates an end-to-end data analytics workflow, starting from raw data exploration and cleaning to SQL-based analysis and Power BI dashboard development.

It provides a structured approach to evaluating vendor performance and converting business data into actionable insights.

## 👩‍💻 Author

**Ekshnoordeep Kaur**

B.Tech – Computer Science and Engineering (2023–2027)

**Skills Demonstrated:** Python | SQL | MySQL | Pandas | NumPy | Data Cleaning | EDA | Power BI | Data Visualization
