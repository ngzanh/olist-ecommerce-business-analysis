# Olist E-commerce Business Analysis

An end-to-end e-commerce data analysis project using **Power BI** to explore business performance, product sales, customer behavior, and operational efficiency based on the Brazilian Olist dataset.

## Project Overview

This project analyzes Olist's e-commerce data to gain insights into business performance and customer experience. The analysis focuses on key business metrics, sales trends, product categories, customer reviews, and delivery-related costs.

The goal is to transform raw data into meaningful insights through data cleaning, data modeling, DAX calculations, and interactive dashboards.

## Objectives

- Analyze overall business performance through revenue, orders, and customer metrics.
- Identify top-performing product categories and customer purchasing patterns.
- Evaluate customer satisfaction through review scores.
- Analyze freight costs and operational performance across different states.
- Build interactive dashboards to support data-driven decision-making.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI | Data modeling, DAX, and dashboard development |
| Excel | Data inspection and preparation |
| Python | Data cleaning and preprocessing |
| SQL | Data querying and analysis |

## Dataset

The project uses the **Brazilian E-Commerce Public Dataset by Olist**.

The cleaned datasets used in this project are stored in the `dataset_cleaned/` directory.

Main datasets include:

- Orders
- Customers
- Order Items
- Payments
- Products
- Reviews

## Data Analysis & Dashboards

### 1. Business Overview

Provides an overview of the overall business performance.

**Key metrics:**
- Total Revenue
- Total Orders
- Total Customers
- Average Order Value (AOV)

**Analysis:**
- Revenue trends over time.
- Revenue by product category.
- Revenue distribution across states.
- Top-performing product categories and regions.

![Business Overview](images/dashboard_overview.png)

### 2. Product Analysis & Customer Reviews

Focuses on product performance and customer purchasing behavior.

**Key metrics:**
- Total Products
- Average Product Price
- Average Review Score
- Average Revenue per Product
- Repeat Customer Rate

**Analysis:**
- Product category performance.
- Product pricing and revenue.
- Customer review distribution.
- Repeat customer behavior.

![Product Analysis](images/product_analysis.png)

### 3. Operations & Customer Experience

Evaluates operational performance and customer experience.

**Key metrics:**
- Average Response Time (Days)
- Average Freight per Order
- Average Review Score
- Total Orders

**Analysis:**
- Freight cost distribution by state.
- Relationship between freight costs and customer reviews.
- Customer review score distribution.
- Operational performance indicators.

![Operations Dashboard](images/operations_dashboard.png)

## Key Insights

Based on the dashboard results:

- São Paulo (SP) is one of the leading states in terms of revenue.
- Health & Beauty is among the top-performing product categories by revenue.
- The average customer review score is approximately 4.0 out of 5.
- The average freight cost is approximately R$22.82 per order.
- The average response time is approximately 2.57 days.

These findings provide an overview of sales performance, customer satisfaction, and operational efficiency.

## Project Structure

```text
olist-ecommerce-business-analysis/
│
├── dataset_cleaned/
│   ├── cleaned_customers.csv
│   ├── cleaned_orders.csv
│   ├── cleaned_order_items.csv
│   ├── cleaned_payments.csv
│   ├── cleaned_products.csv
│   ├── cleaned_reviews.csv
│   └── fact_order_items_final.csv
│
├── images/
│   ├── dashboard_overview.png
│   ├── product_analysis.png
│   └── operations_dashboard.png
│
├── powerBI/
│   └── Olist_Business_Analysis.pbix
│
└── README.md
```

## How to Use

1. Clone this repository:

   ```bash
   git clone https://github.com/ngzanh/olist-ecommerce-business-analysis.git
   ```

2. Open the project folder.
3. Open `powerBI/Olist_Business_Analysis.pbix` using Power BI Desktop.
4. If necessary, update the dataset file paths in Power BI.
5. Explore the interactive dashboards.

## Skills Demonstrated

- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Data Modeling
- DAX Measures & KPI Development
- Data Visualization
- Business Intelligence
- Customer & Product Analysis
- Business Performance Analysis

## Author

**Nguyễn Vân Anh**

- GitHub: [@ngzanh](https://github.com/ngzanh)

---

*This project was developed for learning and portfolio purposes.*
