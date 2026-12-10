# superstore-sales-dashboard-excel
Interactive Excel sales dashboard (pivot tables, slicers and charts) analysing 9,994 order lines of Superstore sales, profit and quantity across regions, categories, segments and time.


# Superstore Sales Dashboard (Excel)

An interactive Excel dashboard built with pivot tables, slicers and charts to
analyse sales, profit and quantity for a US retail (Superstore) dataset.

## Business Objective
Give management a one-page view of sales performance: which regions, categories,
segments and products drive revenue and profit, how sales trend over time, and
where profitability is weak.

## Dataset
- 9,994 order lines (5,009 orders, 793 customers, 49 states, 1,862 products)
- Order dates: Jan 2020 - Dec 2023
- 24 columns: Order ID, Order/Ship Date, Ship Mode, Customer, Segment, Region,
  State, City, Product, Category, Sub-Category, Sales, Quantity, Discount, Profit
- Helper columns added: Year, Month, Daily

## Workbook Structure
| Sheet | Purpose |
|---|---|
| Data | Cleaned source data (Excel Table) |
| Pivot | 11 pivot tables feeding every chart and KPI |
| Sales Dashboard | Final dashboard with KPIs, 7 charts and slicers |
| Detail1 | Drill-through detail behind a pivot value |

## Dashboard Components
**KPIs:** Total Sales, Total Profit, Profit Margin (Profit / Sales), Total Quantity

**Charts (7):**
1. Monthly Sales
2. Sales by Region
3. Sales by City (top cities)
4. Top 10 Product Sales
5. Sales by Category (doughnut)
6. Sales by Segment % (radar)
7. Daily Sales (area)

**Interactivity:** Slicers for Region, Year and Month filter the whole dashboard.

## Excel Skills Demonstrated
- Pivot tables and `GETPIVOTDATA` for dynamic KPIs
- Slicers connected to multiple pivots
- Calculated "Sales %" field
- Combo of bar, doughnut, radar and area charts
- Excel Tables, helper columns (Year, Month, Day) and dashboard layout design

## Key Insights
- **Total sales:** about $2.30M, **profit:** about $286K, **margin:** about 12.5%,
  **units sold:** 37,873
- **Growth:** sales rose from $484K (2020) to $734K (2023); profit rose from
  $50K to $94K
- **Seasonality:** sales peak in Sep, Nov and Dec; Nov (about $349K) and Dec
  (about $332K) are the highest months
- **Regions:** West leads in sales ($725K) and profit margin (14.9%); Central has
  the weakest margin (7.9%)
- **Category:** Technology ($836K, 17.4% margin) and Office Supplies (17.0%) are
  highly profitable; Furniture has similar sales but only a 2.5% margin
- **Loss makers:** Tables (about -$17.7K) and Bookcases (about -$3.5K) lose
  money despite healthy sales
- **Segment:** Consumer drives about 51% of sales; Home Office has the best margin (14%)
- **Shipping:** Standard Class accounts for about 59% of sales
- **Top city:** New York City ($256K), then Los Angeles and Seattle

## Recommendations
- Review discounting and pricing on Tables and Bookcases to stop losses
- Investigate Central region costs and discounts to lift its margin
- Build inventory and marketing plans around the Q4 sales peak
- Grow Technology and Office Supplies, the high-margin categories

## How to Use
Download the `.xlsx` and open it in Excel (2016 or later). Use the Region, Year
and Month slicers on the "Sales Dashboard" sheet.
