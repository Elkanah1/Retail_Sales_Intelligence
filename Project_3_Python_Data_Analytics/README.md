# Project 3 — Python Data Analytics

**Retail Sales Intelligence | Synthetic 2025 dataset | Python, pandas, NumPy, Matplotlib, Seaborn**

## Overview

A reproducible Python exploratory data analysis project using four related retail tables. The work covers data profiling, integrity checks, datetime conversion, joins, business KPIs, aggregation, and visual communication.

The dataset is synthetic and intended for training and portfolio demonstration. The source files do not specify a currency; monetary values are therefore shown without a currency symbol.

## Headline results

| KPI | Result |
|---|---:|
| Transactions / orders | 1,200 |
| Customers | 80 |
| Products | 10 |
| Units sold | 5,259 |
| Revenue | 997,532.50 |
| Cost | 698,817.50 |
| Profit | 298,715.00 |
| Overall profit margin | 29.95% |
| Annual target | 1,169,056.00 |
| Target achievement | 85.33% |

## Data-quality checks

- Zero missing values and zero duplicate rows across the four source tables.
- Zero duplicate customer IDs, product IDs, order IDs, or MonthStart–Region target keys.
- Zero unmatched customer and product references in Sales.
- All 1,200 sales rows joined to customers and products.
- All 48 month-region actuals matched to target records.

## Key findings

- February recorded the highest monthly revenue (107,640.50); November recorded the lowest (53,351.00).
- Rift Valley led regional revenue (436,229.45) and profit (129,672.45); Central had the highest regional margin (31.20%).
- Small Business led segment revenue (395,808.85) and profit (119,468.85).
- Laptop led product revenue (428,102.50); Pen Set had the highest product margin (67.01%).
- Electronics led category revenue (632,344.00); Stationery had the highest category margin (65.61%) on a smaller revenue base.
- Rift Valley was the only region to exceed its annual target (145.87%).
- Aggregate margin declined across observed discount bands from 33.37% at 0% to 17.02% at 20%; this is descriptive association, not causation.
- The top 10 customers contributed 22.17% of total revenue.

## Repository contents

- Retail_Sales_Analysis_Polished.ipynb — polished, reproducible Jupyter notebook
- Data/ — customers.csv, products.csv, sales.csv, targets.csv
- Charts/ — eight exported visualizations (to be added)
- Project_3_Python_Data_Analytics_Report.docx — detailed Word report
- requirements.txt — tested package versions

## Run the notebook

Open this folder in Visual Studio Code, select a Python Jupyter kernel, install dependencies with `python -m pip install -r requirements.txt`, then run all notebook cells. The notebook expects the Data folder beside it.

## Interpretation and limitations

The source is synthetic and covers one calendar year. The discount comparison does not establish causation; product mix, customer mix and other factors may influence margins. One year of records cannot establish long-term retention or reliable future trends. The integrity checks cover the documented fields and relationships, not every possible business rule.
