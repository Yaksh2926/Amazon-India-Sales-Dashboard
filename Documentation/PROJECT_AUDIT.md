# Project Guideline Audit

No standalone project guideline file was found in the repository. This checklist follows the requirements in the supplied task. Status reflects the completed local build.

| Requirement | Status | Evidence / remaining work |
|---|---|---|
| Inspect source, scripts, notebook, docs, and dashboards | Complete | Workbook/CSV, analysis files, HTML, and project docs inspected |
| Standalone guideline file exists | Missing | None found; supplied task used as source of truth |
| README paths match repository | Complete | PBIX, PDF, PNG, original workbook, cleaned CSV, HTML, and analysis report paths checked |
| Check duplicates without deleting | Complete | Root and Dashboard HTML are identical; root and Data CSV have same core totals but different hashes; DAX copies retained |
| Validate cleaned CSV and reconcile workbook | Complete | 10,000 x 13; no blanks, duplicate rows, or duplicate IDs; workbook Sheet1 equals cleaned CSV; totals/status/date range reconciled |
| Preserve existing HTML dashboard | Complete | HTML files unchanged and identical by SHA-256 |
| Open existing HTML dashboard in browser | Complete | Reference HTML dashboard was opened in the user browser; the local HTML copies remain unchanged |
| Build Power BI model and four requested pages | Needs Verification | Four named pages and synced date/category/state/status slicers are present; product ranking, return/cancel rate cards, and state profitability remain absent |
| Verify DAX and relationship | Complete | Active one-to-many Calendar-to-fact relationship and six KPI measures verified; synced slicer category selection and clear behavior checked; status rate measures remain in the DAX reference file only |
| Save a valid PBIX | Complete | `PowerBI/Amazon_India_Sales_Dashboard.pbix` saved; Desktop exported it successfully |
| Capture/prepare dashboard PNG | Complete | `screenshots/dashboard.png` is a 120-dpi raster of the exported Executive Overview page and was visually inspected |
| Export Power BI report PDF | Complete | `screenshots/dashboard.pdf` is a Power BI export; validated as four pages |
| KPI definitions, findings, recommendations, status policy, limitations | Complete | README contains definitions, validated observations, labelled recommendations, and data/status caveats |
| Complete final diff and Git status | Complete | Local status reviewed; no commit or push performed |

## Known report gaps

The four pages are present. The current report has category sales but no product-level ranking; order-status counts and fulfilment/payment sales are shown, but return/cancellation rate cards are not; geographical analysis shows the top ten states by sales, not state profit. Date range, Category, Ship_State, and Order_Status slicers are synchronized across all four pages and category filtering/clearing was checked. These should be treated as follow-up items before calling the report fully interactive or feature-complete.