# Amazon India Sales Dashboard

An exploratory, descriptive dashboard project using the supplied Amazon India sales workbook. It includes a static interactive HTML dashboard and a Power BI Desktop report backed by a cleaned transaction CSV.

## Dashboards

- **HTML dashboard:** [Open the published dashboard](https://yaksh2926.github.io/Amazon-India-Sales-Dashboard/). The local file is [Dashboard/Amazon_India_Business_Dashboard.html](Dashboard/Amazon_India_Business_Dashboard.html). It is a standalone HTML artifact; open it in a current browser and use its filters and chart interactions.
- **Power BI Desktop:** [PowerBI/Amazon_India_Sales_Dashboard.pbix](PowerBI/Amazon_India_Sales_Dashboard.pbix). In this repository, the file is at `C:\Users\Asus\OneDrive\Desktop\Amazon-India-Sales-Dashboard-Repo\PowerBI\Amazon_India_Sales_Dashboard.pbix`. Open it with Power BI Desktop and use the report page tabs and synced slicers for date range, category, state, and order status.
- The tracked [screenshots/dashboard.pdf](screenshots/dashboard.pdf) and [screenshots/dashboard.png](screenshots/dashboard.png) are existing Power BI exports. They were not regenerated as part of this README update. The separate [analysis report](Reports/Amazon_India_Sales_Analysis_Report.pdf) is not a Power BI export.

The tracked PBIX has four report pages:

| Page | Contents |
|---|---|
| Executive Overview | Six KPI cards and a monthly sales and profit trend |
| Product Analysis | Sales by category |
| Order & Operations | Order counts by status; sales by fulfilment and payment method |
| Geographical Analysis | Top ten states by sales |

The report is a partial implementation of the broader analysis. Product-level ranking, return/cancellation rate cards, and state-wise profit visuals are not in the tracked PBIX. The PBIX’s six measures are listed below; status-specific counts are shown by grouping orders by `Order_Status`.

## Objective and data source

The objective is to summarize recorded sales, profit, order volume, products, operations, and geography for management review. The transaction source is the supplied [Amazon Sales Data India.xlsx](Data/Amazon%20Sales%20Data%20India.xlsx), using `Sheet1`. Its upstream publisher or original download URL is not recorded in this repository.

[Data/Amazon_Sales_Cleaned.csv](Data/Amazon_Sales_Cleaned.csv) is the organized 10,000-row, 13-column transaction file used for analysis and the Power BI model. Each inspected row represents one order, with a unique `Order_ID`. The covered order dates are 2024-01-01 through 2026-08-30.

## KPIs in the Power BI report

These definitions and formulas match the six base measures documented for the tracked PBIX in [PowerBI/POWERBI_MODEL_GUIDE.md](PowerBI/POWERBI_MODEL_GUIDE.md) and [PowerBI/Amazon_Dashboard_DAX_Measures.txt](PowerBI/Amazon_Dashboard_DAX_Measures.txt).

| KPI | Definition |
|---|---|
| Total Sales | Sum of recorded `Total_Sales_INR` |
| Total Profit | Sum of recorded `Profit_INR` |
| Total Orders | Distinct count of `Order_ID` |
| Total Units Sold | Sum of `Quantity` |
| Average Order Value | Total Sales divided by Total Orders |
| Profit Margin % | Total Profit divided by Total Sales |

```DAX
Total Sales = SUM ( 'Amazon Sales'[Total_Sales_INR] )
Total Profit = SUM ( 'Amazon Sales'[Profit_INR] )
Total Orders = DISTINCTCOUNT ( 'Amazon Sales'[Order_ID] )
Total Units Sold = SUM ( 'Amazon Sales'[Quantity] )
Average Order Value = DIVIDE ( [Total Sales], [Total Orders], 0 )
Profit Margin % = DIVIDE ( [Total Profit], [Total Sales], 0 )
```

AOV and profit margin are ratios of totals, not averages of row-level ratios. These measures sum the supplied recorded amounts and include all order statuses unless a report filter excludes some rows. The source contains nonzero sales and profit amounts for Cancelled and Returned records; the figures should not be read as net realized revenue or accounting profit without an agreed treatment rule. Return and cancellation rate formulas in the DAX reference file are proposed additions, not measures in the tracked PBIX.

## Findings from the existing analysis

The findings below come from the repository’s analysis summary and profiling of the supplied transaction data:

- Electronics & Mobiles recorded ₹123,569,507.07 in sales, about 79.3% of total recorded sales.
- Amazon (FBA) had the highest recorded sales among fulfilment channels: ₹107,528,288.07.
- UPI had the highest recorded sales among payment methods: ₹78,515,436.26.
- Maharashtra had the highest state sales: ₹29,554,237.21; recorded profit there was ₹6,301,731.56.
- Order counts were Delivered 8,147 (81.47%), Shipped 868 (8.68%), Cancelled 500 (5.00%), and Returned 485 (4.85%).

Overall totals in the inspected data are ₹155,789,893.89 sales, ₹33,167,008.49 profit, 10,000 orders, and 24,926 units. Average order value is ₹15,578.99 and aggregate profit margin is 21.29%.

## Data preparation and checks

The analysis script, [Analysis/analyze_sales.py](Analysis/analyze_sales.py), accepts the source Excel workbook (`Sheet1`) or a CSV. It checks for the 13 expected fields, parses `Order_Date`, trims surrounding whitespace from text fields, and can write a column profile, cleaned CSV, KPI summary, and grouped summaries. Its profile reports missing-value and distinct-value counts, and its KPI summary reports the number of exact duplicate rows.

The repository’s documented data audit records that the workbook’s `Sheet1` and the organized CSV were compared; the CSV had 10,000 rows and 13 expected columns, no missing values, no duplicate rows or repeated order IDs, and a date range of 2024-01-01 to 2026-08-30. The audit also records reconciliation of the overall sales, profit, units, orders, and order-status counts. These are checks recorded in the project audit, not additional checks run while editing this README.

To reproduce the script outputs with Python and the listed dependencies:

```bash
python -m pip install -r Analysis/requirements.txt
python Analysis/analyze_sales.py --input "Data/Amazon Sales Data India.xlsx" --output Analysis/outputs
```

The script writes generated profiles and summaries under `Analysis/outputs`; those generated files are not required to open either dashboard.

## Limitations

- There is no customer identifier, so customer-level analysis is not possible.
- The transaction file has no cost breakdown, refund amounts, or order-status change history.
- Cancelled and Returned rows contain recorded sales and profit values; the source does not define whether those amounts should be reversed.
- The analysis is descriptive. It does not establish why a category, payment method, fulfilment channel, or state has a given result, and it does not forecast future performance.
- `Discount_Pct` is stored as a fraction in the CSV (for example, 0.25 represents 25%).

## Recommendations

- Review the concentration of recorded sales in Electronics & Mobiles and assess the business impact using information beyond this dataset.
- Reconcile the treatment of Cancelled and Returned sales and profit with the business’s accounting rules before interpreting totals as realized amounts.
- Use the state and fulfilment breakdowns to prioritize follow-up analysis; the descriptive results alone do not establish service quality or causes.

## Tools

Excel workbook; Python with Pandas and openpyxl; Power BI Desktop and DAX; HTML, CSS, and JavaScript; Git and GitHub Pages. Python dependencies are listed in [Analysis/requirements.txt](Analysis/requirements.txt).

## Project files

```text
Dashboard/Amazon_India_Business_Dashboard.html
Data/Amazon Sales Data India.xlsx
Data/Amazon_Sales_Cleaned.csv
Analysis/analyze_sales.py
Analysis/Amazon_India_Sales_Analysis.ipynb
Analysis/requirements.txt
PowerBI/Amazon_India_Sales_Dashboard.pbix
PowerBI/Amazon_Dashboard_DAX_Measures.txt
PowerBI/POWERBI_MODEL_GUIDE.md
Documentation/DATA_DICTIONARY.md
Documentation/PROJECT_OVERVIEW.md
Documentation/PROJECT_AUDIT.md
screenshots/dashboard.pdf
screenshots/dashboard.png
Reports/Amazon_India_Sales_Analysis_Report.pdf
README.md
```
