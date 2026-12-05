# Retail Sales Intelligence: Project Report

**Project:** Retail Sales Intelligence System  
**Reporting period:** January–December 2025  
**Platform:** Microsoft Power BI Desktop

## Executive Summary

This report documents the development of a Retail Sales Intelligence System using a synthetic retail dataset covering the 2025 calendar year. The project demonstrates an end-to-end business intelligence workflow: importing structured data, profiling and validating fields, preparing data in Power Query, building a relational data model, creating DAX measures, and designing an interactive Power BI dashboard.

The completed dashboard reports total revenue of approximately **$997,532.50**, total profit of approximately **$298,715.00**, and a profit margin of **29.95%** for the full reporting period. The visuals indicate that Small Business customers contribute the highest revenue, laptops are the leading product by revenue, and Rift Valley leads both revenue and profit among the four regions.

The documented data-quality checks did not identify errors, empty values, duplicate customer identifiers, duplicate product identifiers, negative quantities, negative discount rates, or discount rates above 20% in the fields and checks examined. No corrective replacements or row deletions were required for those checks.

## 1. Project Background and Objectives

The fictional retail business requires a consolidated view of sales performance to support management decisions. The objective was to combine related data sources into a model that allows users to examine revenue, profit, product performance, customer segments, regional performance and monthly trends.

Project objectives:
- Inspect the source data and assess its completeness, validity and consistency.
- Prepare the data for analysis using Power Query and appropriate data types.
- Create a date dimension and establish relationships between fact and dimension tables.
- Develop reusable DAX measures for revenue, profit, orders and profit margin.
- Build an interactive dashboard with five analytical charts, KPI cards and slicers.
- Translate the results into business insights and practical recommendations.

## 2. Dataset Description

The project workbook contains four analytical tables and a ReadMe sheet. Sales is the central transaction table. Products, Customers and Targets provide supporting descriptive and planning information.

| Table / sheet | Rows | Role | Purpose |
|---|---:|---|---|
| Sales | 1,200 | Fact table | Transactions, order and date fields, customer/product keys, quantity, discount, sales amount and total cost |
| Products | 10 | Dimension | Product identifiers, names, categories, unit prices and unit costs |
| Customers | 80 | Dimension | Customer identifiers, names, locations and customer segments |
| Targets | 48 | Planning table | Monthly revenue targets by region |
| ReadMe | — | Documentation | Dataset notes and definitions |

The data covers January to December 2025. `SalesAmount` represents sales after discounts, while `TotalCost` represents the associated product cost. Profit is calculated as net sales revenue less total cost.

## 3. Data Quality Assessment

Data profiling was carried out in Power Query using column quality and distribution information, together with targeted filters to check selected business rules.

| Area checked | Observed result | Interpretation / action |
|---|---|---|
| Sales table profiling | Inspected fields showed 100% valid, 0% errors and 0% empty values in the displayed profiling results | No errors or blanks were identified in the profiled fields |
| Negative quantities | Filtering Quantity below zero returned no rows | No negative quantities were found in this check |
| Negative discounts | Filtering DiscountRate below zero returned no rows | No negative discount rates were found |
| Discounts above 20% | Filtering DiscountRate above 0.20 returned no rows | No discounts above 20% were found |
| Customer identifiers | 80 distinct and 80 unique; 100% valid, 0% errors and 0% empty in the displayed profile | No duplicate customer identifiers were found |
| Product identifiers | 10 distinct and 10 unique; 100% valid, 0% errors and 0% empty in the displayed profile | No duplicate product identifiers were found |

### 3.1 Errors and anomalies identified

No errors or anomalies were found in the specific checks listed above. This does not prove that every possible data-quality issue is absent. The documented checks do not establish, for example, whether customer names are consistently spelled, whether every transaction has a valid matching customer and product, whether order IDs are duplicated inappropriately, or whether all dates fall within the intended reporting period. These can be added in a later quality-assurance iteration.

### 3.2 Data cleaning steps

1. Imported the Sales, Products, Customers and Targets sheets into Power BI.
2. Inspected column quality and data distribution in Power Query.
3. Applied temporary filters to investigate negative quantities and discount values outside the expected range.
4. Checked uniqueness and completeness of CustomerID and ProductID in their respective dimension tables.
5. Removed temporary filters after each check so the full dataset remained available.
6. Applied the Power Query changes using Close & Apply.

Because the checks returned no offending rows, the work was primarily validation rather than corrective cleaning. No records were intentionally deleted, and no values were changed based on the checks documented here.

## 4. Data Transformation and Modelling

### 4.1 Data transformation

| Preparation / transformation | Purpose |
|---|---|
| Data type review | Ensures dates, numeric measures and identifiers are interpreted correctly |
| Power Query validation | Checks completeness, errors and selected business rules before loading |
| Date table creation | Provides a continuous calendar for time-based analysis and monthly reporting |
| Relationship creation | Connects transactions and target records to relevant dimensions |
| DAX measures | Creates reusable calculations that respond to report filters and slicers |

### 4.2 Date table

A dedicated date table was created using the following DAX expression:

```dax
DateTable =
CALENDAR(
    DATE(2025, 1, 1),
    DATE(2025, 12, 31)
)
```

The DateTable provides a continuous calendar from 1 January to 31 December 2025. It filters Sales through OrderDate and Targets through MonthStart.

### 4.3 Data model relationships

| One-side table and key | Many-side table and key | Relationship |
|---|---|---|
| Customers[CustomerID] | Sales[CustomerID] | One-to-many; active; single direction |
| Products[ProductID] | Sales[ProductID] | One-to-many; active; single direction |
| DateTable[Date] | Sales[OrderDate] | One-to-many; active; single direction |
| DateTable[Date] | Targets[MonthStart] | One-to-many; active; single direction |

Sales acts as the central fact table, while Customers, Products and DateTable provide descriptive context. Targets is a separate planning table connected to the date dimension. A future target-versus-actual analysis should also account for Region consistently, for example by introducing a Region dimension shared by Sales and Targets.

## 5. DAX Measures

| Measure | DAX expression | Meaning |
|---|---|---|
| Total Revenue | `Total Revenue = SUM(Sales[SalesAmount])` | Total net sales revenue after discounts |
| Total Profit | `Total Profit = SUM(Sales[SalesAmount]) - SUM(Sales[TotalCost])` | Revenue less total cost |
| Total Orders | `Total Orders = DISTINCTCOUNT(Sales[OrderID])` | Number of distinct orders |
| Profit Margin % | `Profit Margin % = DIVIDE([Total Profit], [Total Revenue], 0)` | Profit as a proportion of revenue |

Total Revenue and Total Profit were formatted as currency, while Profit Margin % was formatted as a percentage with two decimal places. DIVIDE safely handles a potential zero denominator.

## 6. Dashboard Design and Visualisation

The Power BI report page combines three KPI cards, five analytical charts and three slicers. Headline indicators appear at the top, analytical visuals below, and interactive filters on the right.

| Dashboard element | Fields / measure | Question answered |
|---|---|---|
| KPI — Total Revenue | [Total Revenue] | How much net revenue was generated? |
| KPI — Total Profit | [Total Profit] | How much profit was generated? |
| KPI — Profit Margin % | [Profit Margin %] | What proportion of revenue remained as profit? |
| Revenue by Customer Segment | Segment; [Total Revenue] | Which segment contributes the most revenue? |
| Monthly Revenue Trend | DateTable[Date] / Month; [Total Revenue] | How does revenue change across the year? |
| Total Revenue by Region | Region; [Total Revenue] | Which region generates the most revenue? |
| Revenue by Product | ProductName; [Total Revenue] | Which products contribute most to revenue? |
| Total Profit by Region | Region; [Total Profit] | Which regions contribute most to profit? |
| Segment slicer | Customers[Segment] | Can users isolate a customer segment? |
| Region slicer | Region | Can users isolate a region? |
| Date slicer | DateTable[Date] | Can users focus on a selected date range? |

### 6.1 Interactive dashboard testing

The Region and Segment slicers were tested by selecting individual values. The KPI cards and charts changed in response, confirming that the slicers filtered the report. Selecting Rift Valley reduced the regional visuals to that region and updated the other visuals. Selecting Consumer similarly filtered the dashboard to that segment. The date slicer was also tested by narrowing the date range; the KPIs and charts updated. The slicers were reset to restore the full-year view.

## 7. Results and Business Insights

### 7.1 Overall performance

| KPI | Full-year result | Interpretation |
|---|---:|---|
| Total Revenue | $997,532.50 (approx. $997.53K) | The business generated just under $1.0 million in net revenue |
| Total Profit | $298,715.00 (approx. $298.72K) | The business generated approximately $298.7K after recorded product costs |
| Profit Margin | 29.95% | Approximately 29.95 cents of each revenue dollar remained as profit |

### 7.2 Customer segment performance

| Customer segment | Revenue (approx.) | Insight |
|---|---:|---|
| Small Business | $396K | Largest revenue contribution |
| Corporate | $359K | Second-largest contributor |
| Consumer | $242K | Lowest revenue contribution of the three |

Small Business is the leading segment, followed by Corporate and Consumer. Management could investigate whether this segment has a larger customer base, higher order frequency or larger average order value. The chart shows revenue contribution but does not by itself explain the cause of the difference.

### 7.3 Product performance

| Product | Revenue (approx.) | Insight |
|---|---:|---|
| Laptop | $428.10K | Leading product by revenue |
| Desk | $172.53K | Second-largest product contribution |
| Monitor | $117.30K | Third-largest contribution |
| Office Chair | $95.05K | Meaningful supporting product |
| Printer | $72.72K | Mid-range contributor |
| Filing Cabinet | $71.00K | Similar revenue scale to Printer |
| Desk Lamp | $16.99K | Relatively small contribution |
| Wireless Mouse | $14.22K | Relatively small contribution |
| Notebook Pack | $5.57K | Low revenue contribution |
| Pen Set | $4.05K | Lowest revenue contribution |

Laptop revenue is substantially higher than that of the other products and represents approximately 43% of total revenue. Desks and monitors are the next strongest contributors. The business should protect laptop availability and monitor pricing and margins, while assessing whether lower-revenue products support complementary purchases or require a different inventory and promotion strategy.

### 7.4 Regional performance

The regional charts show Rift Valley as the strongest region for both revenue and profit. Western ranks second, while Coast and Central contribute less. Management should examine what drives Rift Valley's performance and whether successful practices can be applied elsewhere. Regional profitability should also be monitored rather than assuming higher revenue always produces a proportionately higher return.

### 7.5 Monthly revenue trend

The monthly line chart shows variation across the year, with stronger months and visible dips. The chart identifies periods for further investigation but does not establish why revenue rose or fell. A next-stage analysis could compare monthly revenue with order volume, average order value, product mix, promotions and regional performance.

## 8. Limitations and Further Data Quality Work

- The dataset is synthetic and should be treated as a learning and portfolio dataset, not verified company performance.
- The documented quality checks cover selected fields and rules; they do not prove that every field is free from all possible issues.
- The dashboard does not yet include average order value, units sold, returns, customer retention or target attainment.
- The Targets table is connected to the date dimension, but a shared Region dimension should be considered before reliable region-level target comparisons are developed.
- Monthly revenue patterns are descriptive; further analysis is needed to explain the drivers of peaks and declines.

## 9. Recommendations

| Priority | Recommendation | Reason |
|---:|---|---|
| 1 | Protect laptop stock availability and monitor laptop profit | Laptops are the largest revenue contributor; stockouts or margin erosion could materially affect results |
| 2 | Develop retention and account-growth initiatives for Small Business customers | Small Business is the highest-revenue segment |
| 3 | Investigate the performance gap between Rift Valley and other regions | Rift Valley leads revenue and profit; successful practices may be transferable |
| 4 | Review lower-revenue products as bundles or complementary purchases | Small products contribute relatively little revenue individually |
| 5 | Extend the dashboard with targets, order volume and average order value | These measures add context and support stronger decisions |
| 6 | Add automated data-quality checks | Referential integrity, duplicate order checks, date validity and text consistency should be tested |

## 10. Conclusion

The Retail Sales Intelligence System demonstrates an introductory end-to-end business intelligence workflow. The source workbook was loaded and inspected, selected data-quality rules were tested, a date dimension and relational model were created, and reusable DAX measures were developed. The Power BI dashboard provides a consolidated view of business performance and allows users to interact with the data through segment, region and date slicers.

The main findings are that the business generated approximately $997.53K in revenue and $298.72K in profit, with a 29.95% profit margin. Small Business is the strongest customer segment, laptops are the leading product, and Rift Valley is the leading region. These findings provide a basis for further investigation and better-informed decisions about inventory, customer development and regional performance.

## Appendix A. Key Measure Definitions

| Term | Definition |
|---|---|
| Revenue | SalesAmount summed across selected transactions; recorded net of discount |
| Cost | TotalCost summed across selected transactions |
| Profit | Revenue minus total cost |
| Profit margin | Profit divided by revenue, expressed as a percentage |
| Distinct orders | Count of unique OrderID values |
| Slicer | Interactive report control that filters visuals by a selected value or range |

## Appendix B. Project Completion Checklist

| Workstream | Completed project work |
|---|---|
| Data import | Imported Sales, Products, Customers and Targets |
| Data quality | Reviewed profiling and tested quantity, discount and key uniqueness checks |
| Data preparation | Applied Power Query changes and loaded prepared tables |
| Data modelling | Created DateTable and four active one-to-many relationships |
| DAX | Created Total Revenue, Total Profit, Total Orders and Profit Margin % measures |
| Visualisation | Created three KPI cards and five analytical charts |
| Interactivity | Added Segment, Region and Date slicers and tested filter behaviour |
| Reporting | Documented findings, limitations and recommendations |
