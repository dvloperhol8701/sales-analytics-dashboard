# Sales Analytics Dashboard

## Project Overview

The Sales Analytics Dashboard uses SQL to analyze sales performance and profitability across product categories, geographical regions, and individual products. The project identifies top-performing categories and regions, highlights the most and least profitable products, and examines loss-making products to support data-driven business decisions.

## Dataset

The project uses a sales dataset containing **10,194 records** and **21 columns**, including order dates, customer details, shipping information, product categories, sales, quantity, discount, and profit.

The dataset also includes supporting `people` and `returns` tables. The analysis in this project primarily uses the `orders` table.

## Tools & Technologies

- **MySQL Server 8.0** — database engine
- **MySQL Workbench** — database management and SQL query execution
- **SQL** — data aggregation, grouping, filtering, sorting, and analysis

## Analyses Performed

1. Sales and profit by product category
2. Sales and profit by region
3. Top 10 most profitable products
4. Top 10 least profitable products
5. Number of loss-making products and their combined loss
6. Overall business performance, including sales, profit, quantity sold, and distinct orders

The complete SQL script is available in [`sales_analysis_queries.sql`](sales_analysis_queries.sql).

## Key Findings

### Overall Performance

| Metric | Result |
|---|---:|
| Overall Sales | 2,326,534.35 |
| Overall Profit | 292,296.81 |
| Total Quantity Sold | 38,654 |
| Distinct Orders | 5,111 |
| Records Analyzed | 10,194 |

### Performance by Category

| Category | Total Sales | Total Profit |
|---|---:|---:|
| Technology | 839,893.28 | 146,543.38 |
| Furniture | 754,747.76 | 19,730.00 |
| Office Supplies | 731,893.31 | 126,023.44 |

**Insight:** Technology generated the highest sales and profit. Furniture had the second-highest sales but the lowest profit among the three categories.

### Performance by Region

| Region | Total Sales | Total Profit |
|---|---:|---:|
| West | 739,813.61 | 110,798.82 |
| East | 691,828.17 | 94,883.26 |
| Central | 503,170.67 | 39,865.31 |
| South | 391,721.91 | 46,749.43 |

**Insight:** The West region led in both sales and profit. Central generated more sales than South but less profit.

### Product Profitability

- The **Canon imageCLASS 2200 Advanced Copier** was the most profitable product, with **25,199.93** in profit.
- The **Cubify CubeX 3D Printer Double Head Print** had the largest loss among the products in the bottom 10, at **-8,879.97**.
- **300 products** had negative total profit, with a combined loss of **77,599.68**.

## Business Recommendations

- Review pricing, discounting, and costs for products with negative total profit.
- Investigate Furniture profitability despite its relatively high sales.
- Study the sales and operational practices contributing to the West region's strong performance.
- Use product-level profitability, not sales alone, when evaluating product performance.

## Repository Structure

```text
Sales-Analytics-Dashboard/
├── README.md
└── sales_analysis_queries.sql
```

## Notes

- Monetary values are shown to two decimal places in the query results.
- `Total_Orders` counts distinct order IDs; the 10,194 dataset records represent individual product/order lines, not 10,194 distinct orders.
- Findings reflect the imported dataset and the SQL query results recorded for this project.
