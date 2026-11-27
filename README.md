# Amazon India Sales Dashboard

An exploratory and descriptive analysis of the supplied Amazon India sales workbook. The project includes an interactive HTML dashboard, a Power BI Desktop report, and supporting analysis files.

## Project at a glance

- **Dataset:** 10,000 order records and 13 columns
- **Date range:** 1 January 2024 – 30 August 2026
- **Dashboards:** Interactive HTML and Power BI Desktop
- **Analysis tools:** Python, Pandas, Excel, Power BI, and DAX

## Dashboards

### Interactive HTML dashboard

- [Open the published dashboard](https://yaksh2926.github.io/Amazon-India-Sales-Dashboard/)
- Local file: `Dashboard/Amazon_India_Business_Dashboard.html`

The HTML dashboard is a standalone file. Open it in a current web browser to use its filters and chart interactions.

### Power BI report

- File: `PowerBI/Amazon_India_Sales_Dashboard.pbix`

Open the file in Power BI Desktop. Use the report page tabs and slicers to explore the data. The report includes four pages:

| Page | Contents |
|---|---|
| Executive Overview | Six KPI cards and monthly sales and profit trends |
| Product Analysis | Sales by category |
| Orders & Operations | Orders by status; sales by fulfilment channel and payment method |
| Geographical Analysis | Top ten states by sales |

The tracked report is a partial implementation of the broader analysis. Product-level rankings, return and cancellation rate cards, and state-wise profit visuals are not included.

### Report exports and analysis PDF

- Power BI exports: `screenshots/dashboard.png` and `screenshots/dashboard.pdf`
- Separate analysis report: `Reports/Amazon_India_Sales_Analysis_Report.pdf`

The screenshot and dashboard PDF are existing Power BI exports; they were not regenerated as part of the README update. The analysis report PDF is a separate document, not a Power BI export.

## Objective and data source

The project summarizes recorded sales, profit, order volume, product categories, fulfilment, payment methods, and geography for management review.

The source workbook is `Data/Amazon Sales Data India.xlsx`, using `Sheet1`. The workbook’s original publisher or download URL is not recorded in this repository.

The cleaned transaction file used for analysis and the Power BI model is `Data/Amazon_Sales_Cleaned.csv`. It contains 10,000 rows and 13 columns. Each inspected row represents one order, with a unique `Order_ID`.

## Key findings

The findings below are based on the repository’s existing analysis of the supplied data:

- **Electronics & Mobiles** recorded ₹123,569,507.07 in sales, approximately 79.3% of total recorded sales.
- **Amazon (FBA)** had the highest recorded sales among fulfilment channels: ₹107,528,288.07.
- **UPI** had the highest recorded sales among payment methods: ₹78,515,436.26.
- **Maharashtra** had the highest state sales: ₹29,554,237.21, with recorded profit of ₹6,301,731.56.
- Order statuses were: Delivered 8,147 (81.47%), Shipped 868 (8.68%), Cancelled 500 (5.00%), and Returned 485 (4.85%).

### Overall metrics

| Metric | Value |
|---|---:|
| Total recorded sales | ₹155,789,893.89 |
| Total recorded profit | ₹33,167,008.49 |
| Total orders | 10,000 |
| Total units sold | 24,926 |
| Average order value | ₹15,578.99 |
| Aggregate profit margin | 21.29% |

## KPI definitions

The following definitions match the six base measures documented for the tracked PBIX in `PowerBI/POWERBI_MODEL_GUIDE.md` and `PowerBI/Amazon_Dashboard_DAX_Measures.txt`.

| KPI | Definition |
|---|---|
| Total Sales | Sum of `Total_Sales_INR` |
| Total Profit | Sum of `Profit_INR` |
| Total Orders | Distinct count of `Order_ID` |
| Total Units Sold | Sum of `Quantity` |
| Average Order Value | Total Sales ÷ Total Orders |
| Profit Margin % | Total Profit ÷ Total Sales |

```DAX
Total Sales = SUM ( 'Amazon Sales'[Total_Sales_INR] )
Total Profit = SUM ( 'Amazon Sales'[Profit_INR] )
Total Orders = DISTINCTCOUNT ( 'Amazon Sales'[Order_ID] )
Total Units Sold = SUM ( 'Amazon Sales'[Quantity] )
Average Order Value = DIVIDE ( [Total Sales], [Total Orders], 0 )
Profit Margin % = DIVIDE ( [Total Profit], [Total Sales], 0 )
```

Average order value and profit margin are calculated as ratios of totals, not as averages of row-level ratios. Unless filtered otherwise, the measures include all order statuses.

**Important:** Cancelled and Returned records contain nonzero sales and profit values in the source data. Therefore, the totals should not be interpreted as net realized revenue or accounting profit without an agreed treatment rule. Return and cancellation rate formulas in the DAX reference file are proposed additions; they are not measures in the tracked PBIX.

## Data preparation and validation

The analysis script, `Analysis/analyze_sales.py`, accepts the source Excel workbook (`Sheet1`) or a CSV. It:

- Checks for the 13 expected fields
- Parses `Order_Date`
- Trims surrounding whitespace from text fields
- Can generate column profiles, a cleaned CSV, KPI summaries, and grouped summaries
- Reports missing-value and distinct-value counts, as well as exact duplicate-row counts

The project audit records that the workbook and organized CSV were compared. It reports that the CSV contains 10,000 rows and 13 expected columns, with no missing values, duplicate rows, or repeated order IDs. It also records reconciliation of overall sales, profit, units, orders, and order-status counts, and a date range of 1 January 2024 through 30 August 2026.

These checks are documented in the project audit; they were not rerun while editing this README.

### Reproduce the analysis

Install the listed Python dependencies and run:

```bash
python -m pip install -r Analysis/requirements.txt
python Analysis/analyze_sales.py --input "Data/Amazon Sales Data India.xlsx" --output Analysis/outputs
```

Generated profiles and summaries are written to `Analysis/outputs`. These files are not required to open either dashboard.

## Limitations

- The dataset has no customer identifier, so customer-level analysis is not possible.
- It contains no cost breakdown, refund amounts, or order-status change history.
- Cancelled and Returned rows contain recorded sales and profit values; the source does not specify whether these amounts should be reversed.
- The analysis is descriptive. It does not establish why a category, payment method, fulfilment channel, or state has a particular result, and it does not forecast future performance.
- `Discount_Pct` is stored as a fraction in the CSV; for example, `0.25` represents 25%.

## Recommendations

- Review the concentration of recorded sales in Electronics & Mobiles and assess its business impact using information beyond this dataset.
- Confirm how Cancelled and Returned sales and profit should be treated before interpreting the totals as realized amounts.
- Use the state and fulfilment breakdowns to prioritize further analysis. The descriptive results alone do not establish service quality or its causes.

## Tools used

Excel, Python, Pandas, openpyxl, Power BI Desktop, DAX, HTML, CSS, JavaScript, Git, and GitHub Pages.

Python dependencies are listed in `Analysis/requirements.txt`.

## Repository structure

```text
Dashboard/
  Amazon_India_Business_Dashboard.html
Data/
  Amazon Sales Data India.xlsx
  Amazon_Sales_Cleaned.csv
Analysis/
  analyze_sales.py
  Amazon_India_Sales_Analysis.ipynb
  requirements.txt
PowerBI/
  Amazon_India_Sales_Dashboard.pbix
  Amazon_Dashboard_DAX_Measures.txt
  POWERBI_MODEL_GUIDE.md
Documentation/
  DATA_DICTIONARY.md
  PROJECT_OVERVIEW.md
  PROJECT_AUDIT.md
screenshots/
  dashboard.pdf
  dashboard.png
Reports/
  Amazon_India_Sales_Analysis_Report.pdf
README.md
```
