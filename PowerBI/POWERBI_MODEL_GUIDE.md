# Power BI Model and Desktop Build Guide

## Current status

A valid Power BI Desktop report is saved at `PowerBI/Amazon_India_Sales_Dashboard.pbix`. It contains the `Amazon Sales` fact table, a marked `Calendar` date table, the active one-to-many date relationship, six KPI measures, and all four requested report pages. Date range, Category, Ship_State, and Order_Status slicers are synchronized across the four pages. Category filtering and clear-filter behavior were checked. The PBIX was exported to a four-page PDF; the PNG is a 120-dpi raster of the Executive Overview PDF page. Product-level ranking, return/cancellation rate cards, and state-profit visuals remain follow-up enhancements.

## Source and model

Import `Data/Amazon_Sales_Cleaned.csv` using **Get data > Text/CSV**. Use the organized `Data/` copy. Rename the table to `Amazon Sales`; use these verified fields:

`Order_ID`, `Order_Date`, `Category`, `Product`, `Quantity`, `Unit_Price_INR`, `Discount_Pct`, `Total_Sales_INR`, `Profit_INR`, `Payment_Method`, `Fulfillment`, `Order_Status`, `Ship_State`.

Set `Order_ID` to Text; `Order_Date` to Date; `Quantity` to Whole number; `Discount_Pct` to Decimal number; `Unit_Price_INR`, `Total_Sales_INR`, and `Profit_INR` to Fixed decimal number or Decimal number. Set remaining fields to Text. Format INR measures as currency with two decimals and percentage measures as percentage.

Create a date table with **Modeling > New table**:

```DAX
Calendar =
ADDCOLUMNS (
    CALENDAR ( MIN ( 'Amazon Sales'[Order_Date] ), MAX ( 'Amazon Sales'[Order_Date] ) ),
    "Year", YEAR ( [Date] ),
    "Month", FORMAT ( [Date], "MMM" ),
    "Month Number", MONTH ( [Date] ),
    "Year-Month", FORMAT ( [Date], "MMM yyyy" ),
    "Year-Month Sort", YEAR ( [Date] ) * 100 + MONTH ( [Date] )
)
```

Mark `Calendar` as the date table using `Calendar[Date]`. Create an active one-to-many relationship from `Calendar[Date]` to `Amazon Sales[Order_Date]`. Sort `Calendar[Year-Month]` by `Calendar[Year-Month Sort]`.

## Measures

The PBIX currently contains the six base measures below. The status-specific measures that follow are in `Amazon_Dashboard_DAX_Measures.txt` as recommended additions; they have not yet been added to the PBIX. Base measures aggregate recorded amounts across all statuses; status filters in a visual/slicer still apply normally.

```DAX
Total Sales = SUM ( 'Amazon Sales'[Total_Sales_INR] )
Total Profit = SUM ( 'Amazon Sales'[Profit_INR] )
Total Orders = DISTINCTCOUNT ( 'Amazon Sales'[Order_ID] )
Total Units Sold = SUM ( 'Amazon Sales'[Quantity] )
Average Order Value = DIVIDE ( [Total Sales], [Total Orders], 0 )
Profit Margin % = DIVIDE ( [Total Profit], [Total Sales], 0 )
Delivered Orders = CALCULATE ( [Total Orders], 'Amazon Sales'[Order_Status] = "Delivered" )
Shipped Orders = CALCULATE ( [Total Orders], 'Amazon Sales'[Order_Status] = "Shipped" )
Returned Orders = CALCULATE ( [Total Orders], 'Amazon Sales'[Order_Status] = "Returned" )
Cancelled Orders = CALCULATE ( [Total Orders], 'Amazon Sales'[Order_Status] = "Cancelled" )
Return Rate % = DIVIDE ( [Returned Orders], CALCULATE ( [Total Orders], REMOVEFILTERS ( 'Amazon Sales'[Order_Status] ) ), 0 )
Cancellation Rate % = DIVIDE ( [Cancelled Orders], CALCULATE ( [Total Orders], REMOVEFILTERS ( 'Amazon Sales'[Order_Status] ) ), 0 )
```

`DISTINCTCOUNT(Order_ID)` is appropriate because the current source has one row per unique ID; it also remains safer than row count if the model is later expanded. AOV and margin are ratios of sums. Do not average row-level AOV or margin. Do not create customer metrics: no customer identifier exists.

## Report pages

Use a consistent title band, restrained accessible colors, clear labels, INR/percentage formatting, and slicers that affect the page. Implemented synced slicers: Order_Date date range, Category, Ship_State, and Order_Status. Category filtering and clear-filter behavior were checked across pages. Fulfillment and Payment_Method slicers are not currently configured.

1. **Executive Overview (implemented):** six KPI cards for Total Sales, Total Profit, Total Orders, Total Units Sold, Average Order Value, and Profit Margin %, plus monthly Total Sales and Total Profit by Calendar Year-Month. The monthly visual is sorted chronologically.
2. **Product Analysis (partial):** sales by Category is present. A ranked product table/bar chart is not yet implemented.
3. **Order & Operations (partial):** order counts by Order_Status and sales by Fulfillment and Payment_Method are present. Returned/cancelled rates are not separate measures in the PBIX. The source records nonzero amounts for Cancelled and Returned statuses.
4. **Geographical Analysis (partial):** sales by state is shown for the top ten states. A state-profit visual is not yet implemented.

## Validate the report

Before saving, check that grand totals agree with the source CSV: 10,000 orders/rows; sales ₹155,789,893.89; profit ₹33,167,008.49; 24,926 units; AOV ₹15,578.99; margin 21.29%. Status count reference: Delivered 8,147; Shipped 868; Cancelled 500; Returned 485. If a slicer is active, clear it before comparing overall totals. Ensure each status count sums to 10,000 and monthly visuals sort chronologically.

## Save, screenshot, and PDF export

The delivered files are `PowerBI/Amazon_India_Sales_Dashboard.pbix`, `screenshots/dashboard.pdf`, and `screenshots/dashboard.png`. The PDF was exported from Power BI Desktop and contains four pages. The PNG is a 120-dpi raster of PDF page 1 (Executive Overview), not a screenshot of the editor.

To regenerate after report edits:

1. Save the PBIX at `PowerBI/Amazon_India_Sales_Dashboard.pbix`.
2. Use **File > Export > Export to PDF** to refresh `screenshots/dashboard.pdf`.
3. Rasterize the first page at 120 dpi to refresh `screenshots/dashboard.png`.
4. Reopen the PBIX and exported PDF/PNG to confirm they are valid and legible.
The existing `Reports/Amazon_India_Sales_Analysis_Report.pdf` is a separate analysis report and must be preserved; it is not a substitute for the Power BI export.
