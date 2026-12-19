# Superstore Sales & Profit Dashboard (Power BI)

An interactive Power BI dashboard that analyses sales, profit and profit margin on the Superstore dataset (2023 – 2026). It shows performance by category, region, customer segment, state and sub-category, with slicers to filter by date, region, segment and category.

![Superstore Sales & Profit Dashboard](images/superstore_analysis.png)

## Key Metrics

| Metric | Value |
|---|---|
| Total Sales | $2.33M |
| Total Orders | 5,111 |
| Total Profit | $292.3K |
| Profit Margin | 12.56% |

## Key Insights

- **Sales are spread evenly across categories:** Technology leads with 36.1% of sales, followed by Furniture (32.4%) and Office Supplies (31.5%).
- **West is the strongest region** with about $0.74M in sales, followed by East ($0.69M), Central ($0.50M) and South ($0.39M).
- **Consumer is the largest segment** at 50.3% of sales, with Corporate at 30.8% and Home Office at 18.9%.
- **Copiers, Phones and Accessories are the top profit drivers** at roughly $56K, $45K and $42K respectively.
- **Profit margin stands at 12.56%** overall, so there is room to improve through the low-profit sub-categories.

## Dashboard Features

- **KPI cards:** Total Sales, Total Orders, Total Profit, Profit Margin %
- **Slicers:** Order Date, Region, Segment, Category
- **Monthly Sales & Profit:** line chart showing the trend over time
- **Sales by Category** and **Sales by Segment:** donut charts
- **Sales by Region:** bar chart
- **Total Profit by Sub-Category:** bar chart
- **Sales by State/Province:** map visual

## Tools & Skills Used

- **Power BI Desktop:** report design, data modelling, interactive visuals
- **DAX:** calculated measures for KPIs and year-over-year analysis
- **Data modelling:** Orders, People and Returns tables
- **Dashboard design:** KPI cards, slicers, consistent layout and formatting

## DAX Measures

```DAX
Total Sales = SUM(Orders[Sales])

Total Profit = SUM(Orders[Profit])

Total Orders = DISTINCTCOUNT(Orders[Order ID])

Profit Margin % = DIVIDE([Total Profit], [Total Sales])

Sales LY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(Orders[Order Date]))

Sales YoY % = DIVIDE([Total Sales] - [Sales LY], [Sales LY])
```

## Dataset

The Superstore sample dataset, a retail dataset with orders, sales, profit, quantity, customer segments, regions, products and returns. The files are in the `data` folder.

## Repository Structure

```
├── Sifa - BDA-15 SuperStore.pbix   # Power BI report
├── data/                           # Superstore dataset
├── images/                         # Dashboard screenshot
└── README.md
```

## How to Use

1. Download `Sifa - BDA-15 SuperStore.pbix` from this repository.
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free to download).
3. Use the slicers (date, region, segment, category) to explore the data.
4. Click any chart element to cross-filter the other visuals.

## Author

**Sifa Momin**
Aspiring Data Analyst / Data Engineer | PGCP-BDA, CDAC

[LinkedIn](https://www.linkedin.com/in/sifamomin/) | [GitHub](https://github.com/sifamomin12345)
