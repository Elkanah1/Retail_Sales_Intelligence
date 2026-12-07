# Retail Sales Intelligence System

An end-to-end business intelligence portfolio project using a synthetic 2025 retail dataset and Microsoft Power BI.

## Project overview

This project transforms retail transaction data into an interactive dashboard for examining revenue, profit, products, customer segments, regional performance and monthly sales trends.

The workflow documented in this repository includes:
- Data import and quality profiling in Power Query
- Validation checks for missing/error values, quantities and discount rates
- Data modelling with a dedicated date table and one-to-many relationships
- DAX measures for revenue, profit, distinct orders and profit margin
- A Power BI dashboard with three KPI cards, five analytical charts and three slicers
- Business findings, recommendations and limitations

## Dataset

The synthetic workbook contains:

| Table | Rows | Purpose |
|---|---:|---|
| Sales | 1,200 | Transaction-level sales data |
| Products | 10 | Product attributes and costs |
| Customers | 80 | Customer details and segments |
| Targets | 48 | Monthly revenue targets by region |

The reporting period is January–December 2025. `SalesAmount` is net of discount; `TotalCost` is the associated product cost. The source data does not specify a currency, so monetary figures are shown without a currency symbol.

## Dashboard

The report contains three KPI cards:
- Total Revenue
- Total Profit
- Profit Margin %

It also contains five charts:
1. Revenue by Customer Segment
2. Monthly Revenue Trend
3. Total Revenue by Region
4. Revenue by Product
5. Total Profit by Region

Interactive slicers allow users to filter by Segment, Region and Date.

![Retail Sales Intelligence Power BI dashboard](Screenshots/Retail_Sales_Intelligence_Dashboard.png)

## Full-year headline results

| KPI | Result |
|---|---:|
| Total Revenue | 997,532.50 |
| Total Profit | 298,715.00 |
| Profit Margin | 29.95% |

Key observations in the report include Small Business as the highest-revenue customer segment, Laptop as the leading product by revenue, and Rift Valley as the leading region for revenue and profit.

## Data quality and preparation

The project report documents checks for:
- Power Query column quality (valid, error and empty values)
- Negative quantities
- Negative discount rates
- Discount rates greater than 20%
- CustomerID and ProductID uniqueness

No anomalies were found in the specific checks documented. The work was therefore primarily validation rather than corrective cleaning; temporary filters were removed and the complete dataset was retained.

## Tools and techniques

- Microsoft Power BI Desktop
- Power Query
- DAX
- Microsoft Excel

## Repository contents

- `README.md` — project overview and documentation
- `Retail_Sales_Intelligence.pbix` — editable Power BI report file
- `Retail_Sales_Intelligence_Dataset.xlsx` — synthetic source workbook
- `Retail Sales Intelligence Project Report.docx` — detailed Word report
- [Project report (Markdown)](Report/Retail_Sales_Intelligence_Project_Report.md) — readable report version

The source dataset, Power BI file, Word report and dashboard screenshot have been uploaded.

## Limitations and next steps

The data is synthetic and does not represent a real company. The current dashboard focuses on descriptive sales and profit analysis. The Targets table has been imported and related to the date table, but a full actual-versus-target analysis, especially by region, remains future work. A shared Region dimension and additional measures are recommended before building those comparisons.

Further development could include average order value, order volume, customer retention and product-level profitability. The repository now also includes a Python exploratory-analysis companion using the same synthetic 2025 retail dataset: [Project 3 — Python Data Analytics](Project_3_Python_Data_Analytics/README.md).

## Other projects in this GitHub portfolio

### SQL projects and exercises
- [SQL Project 1](https://github.com/Elkanah1/SQL_Project1)
- [SQL Project 2](https://github.com/Elkanah1/SQL_Project2)
- [SQL Project 3](https://github.com/Elkanah1/SQL_Project3)
- [SQL Project 4](https://github.com/Elkanah1/SQL_Project4)
- [SQL duplicate-record exercise 1](https://github.com/Elkanah1/Query1)
- [SQL duplicate-record exercise 2](https://github.com/Elkanah1/Query2)
- [SQL library-management queries](https://github.com/Elkanah1/Queries)
- [SQL and Tableau documentation archive](https://github.com/Elkanah1/SQL_Tablea_Docs)

### Tableau projects
- Tableau Project 1 archive: included in the [combined SQL and Tableau Project 1 archive](https://github.com/Elkanah1/PROJECT1).
- [Tableau Project 2](https://github.com/Elkanah1/Tableau_Project2)
- [Tableau Project 3](https://github.com/Elkanah1/Tableau_Project3)

### Other technical work
- [Combined SQL and Tableau Project 1 archive](https://github.com/Elkanah1/PROJECT1)
- [Accident Investigation OWL Ontology](https://github.com/Elkanah1/ONTO)
