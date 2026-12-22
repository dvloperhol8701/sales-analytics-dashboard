# Sales Analytics Dashboard

## Project Overview

The Sales Analytics Dashboard uses SQL to analyze sales performance and profitability across product categories, geographical regions, and individual products. The project identifies top-performing categories and regions, highlights the most and least profitable products, and examines loss-making products to support data-driven business decisions.

## Dataset

The project uses a sales dataset containing **10,194 records** and **21 columns**, including order dates, customer details, shipping information, product categories, sales, quantity, discount, and profit.

The dataset also includes supporting `people` and `returns` tables. The analysis in this project primarily uses the `orders` table.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| MySQL Server 8.0 | Relational database |
| MySQL Workbench | Database management, data import, and SQL queries |
| SQL | Data aggregation, filtering, grouping, joins, and profitability analysis |
| Microsoft Power BI | Interactive dashboard and data visualization |
| Julius AI | Dashboard prototyping and visualization comparison |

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
sales-analytics-dashboard/
│
├── Dashboard_Screenshots/
│   ├── Sales Analytics Dashboard.jpg
│   └── Sales_Analytics_Dashboard_power_bi.jpg
├── MySQL test import file/
│   └── test_import.csv
│
├── dashboard references/
│   ├── Sales Analytics Dashboard_files/
│   │   ├── public-artifact-analytics.js.download
│   │   └── [other supporting dashboard asset]
│   ├── Sales Analytics Dashboard.html
│   ├── Sales Analytics Dashboard.pdf
│   └── Sales Analytics Dashboard.pptx
│
├── data/
│   └── [orders, people, and returns dataset files]
│
├── README.md
├── Sales_Analytics_Dashboard.pbix
└── sales_analysis_queries.sql
```

## Dashboard Preview

### Julius AI Dashboard

The following dashboard was created using Julius AI to explore the dataset and generate an interactive sales analytics report.

![Sales Analytics Dashboard - Julius AI](Dashboard_Screenshots/Sales%20Analytics%20Dashboard.jpg)

*Dashboard reference created using Julius AI.*

### Power BI Dashboard

The following dashboard was created using Power BI, providing similar results and generate an interactive sales analytics report.

![Sales Analytics Dashboard - Julius AI](Dashboard_Screenshots/Sales_Analytics_Dashboard_power_bi.jpg)

**Folder and file purposes**

- `Dashboard_Screenshots/` stores dashboard screenshots. The JPG shown above is the Julius AI dashboard reference.
- `MySQL test import file/` contains `test_import.csv`, a small file for testing the MySQL Workbench Table Data Import Wizard before importing the main datasets.
- `dashboard references/` stores the Julius AI dashboard export and its supporting files. Keep `Sales Analytics Dashboard_files/` alongside the HTML file because the exported page may rely on those assets to display correctly.
- `data/` contains the prepared `orders`, `people`, and `returns` datasets. Keep the actual filenames and formats consistent with your SQL queries and import instructions.
- `Sales_Analytics_Dashboard.pbix` is the Power BI report.
- `sales_analysis_queries.sql` contains the SQL queries used for the analysis.
- `README.md` documents the project, setup, findings, and import troubleshooting.


## Notes

- Monetary values are shown to two decimal places in the query results.
- `Total_Orders` counts distinct order IDs; the 10,194 dataset records represent individual product/order lines, not 10,194 distinct orders.
- Findings reflect the imported dataset and the SQL query results recorded for this project.
- **Run the small `test_import` file through the MySQL Workbench Table Data Import Wizard before importing the full datasets.** This preliminary test helps verify that Workbench can connect to the intended MySQL server and complete a basic table import. If the test import fails, troubleshoot the connection and import setup before proceeding with the larger files.
- The Table Data Import Wizard is intended for delimited text files such as CSV. If your test file is an Excel workbook (`.xlsx`), save or export a copy as **CSV** first, then select that CSV file in the wizard.

## How to Run the SQL Analysis

1. Install MySQL Server and MySQL Workbench.
2. Confirm that the MySQL Server service is running.
3. Create a database for the project (for example, `sales_analytics`).
4. Test the Workbench table-import process with `data/test_import.csv` before importing the full datasets.
5. Import `orders.csv`, `people.csv`, and `returns.csv` into the database.
6. Open `sql/sales_analysis_queries.sql` in MySQL Workbench.
7. Select the `sales_analytics` database and run the queries.

The exact table and column names in the SQL script must match the imported tables.

### Check whether the MySQL80 service is running

On Windows, follow these steps:

1. Press **Windows + R** on your keyboard.
2. Type `services.msc` and press **Enter**.
3. In the Services window, find **MySQL80**.
4. Check the **Status** column to see whether the service is running.
5. If it is stopped, right-click **MySQL80** and select **Start**. You can also double-click the service to open its Properties window and use the **Start** button.
6. If the service is already running but Workbench still cannot connect or the import continues to fail, right-click **MySQL80** and select **Restart**. You can also use the **Restart** option if it is available in the service context menu.

After starting or restarting the service, return to MySQL Workbench and try connecting again. If the import still fails, also check the selected server connection, username and password, database name, file format, column mapping, and any error message shown by the wizard.

## Project Files

- Power BI report: [`Sales_Analytics_Dashboard.pbix`](Sales_Analytics_Dashboard.pbix)
- SQL analysis: [`sales_analysis_queries.sql`](sales_analysis_queries.sql)
- Julius AI dashboard screenshot: [`Dashboard_Screenshots/Sales Analytics Dashboard.jpg`](Dashboard_Screenshots/Sales%20Analytics%20Dashboard.jpg)
- MySQL import test: [`MySQL test import file/test_import.csv`](MySQL%20test%20import%20file/test_import.csv)
- Julius AI exported dashboard: [`dashboard references/Sales Analytics Dashboard.html`](dashboard%20references/Sales%20Analytics%20Dashboard.html)

*The HTML dashboard export should remain in the same folder as its companion `Sales Analytics Dashboard_files/` directory.*


