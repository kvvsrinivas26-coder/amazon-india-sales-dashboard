# amazon-india-sales-dashboard
Student: kada veera Venkata srinivas 
Tool used: Microsoft Excel
> **Submission status:** Draft. Complete every item marked `PENDING` using your actual workbook before submitting this repository. Do not publish invented figures or claim that checks were completed when they were not.
1. Project overview
This project presents an interactive Excel dashboard for analysing Amazon India sales data. It is intended to help a reviewer or business user examine sales performance over time and compare performance across product categories, products, order status, payment methods, fulfilment methods and states.
The dashboard should bring the key metrics and supporting charts together on one page so that users can explore the data with the available filters and slicers.
2. Dataset
Original dataset: `data/Amazon_Sales_Data_India.xlsx`
Source: Original project dataset supplied for the assignment.
Number of rows: PENDING - record the number of data rows, excluding the header.
Number of columns: PENDING - record the number of columns.
Date range: PENDING - record the earliest and latest dates from the original dataset.
Sections/requirements covered: Overall sales performance and monthly trend; categories and top products; order status, returns and cancellations; payment methods; fulfilment methods; and state-level performance.
The file in `data/` must remain an unchanged copy of the dataset as received. Any cleaned or transformed version should be saved separately and clearly named.
3. Data preparation
Document the actual steps performed in the workbook. Do not mark a check as complete until you have verified it.
Missing values: PENDING - describe which columns were checked and how missing values were handled.
Duplicate records: PENDING - state whether duplicates were found and what action was taken.
Data types: PENDING - describe checks for dates, numeric values, text fields and other relevant types.
Date handling: PENDING - confirm that the original date column was preserved and that the first and last dates match the source dataset.
Fields created: PENDING - list calculated fields, such as Month-Year or Net Sales, only if they are actually present in the workbook.
Cancelled orders: PENDING - explain whether cancelled orders are excluded from sales calculations or shown separately, and why.
Returned orders: PENDING - explain how returned orders are identified and how they affect sales, profit and the return-rate calculation.
If a cleaned dataset is created, save it as `data/cleaned_data.xlsx`. Keep the original dataset unchanged.
4. KPI definitions
Use the exact field names and calculation logic from the Excel workbook. The definitions below are suggested descriptions; verify that they match your actual dashboard before submission.
Total Sales: Sum of the sales amount included in the dashboard's sales calculation. State the exact source column or Excel measure and explain whether cancelled and returned orders are excluded, included or reported separately.
Profit Margin %: `Total Profit / Total Sales * 100`. State the exact profit and sales fields used and how returns/cancellations are treated.
Return Rate %: `Number of Returned Orders / Number of Orders * 100`. State the exact status condition and denominator used. Make clear whether cancelled orders are excluded from the denominator.
Exact Excel formulas or PivotTable measures: PENDING - add the actual formulas/measures and their source fields. Ensure each KPI card is linked to its formula or PivotTable result and changes when a relevant slicer is applied.
5. Dashboard preview
![Amazon India Sales Dashboard](screenshots/dashboard.png)
The full-page dashboard image should be saved at `screenshots/dashboard.png`. A PDF export of the dashboard should also be saved at `screenshots/dashboard.pdf`.
6. Key findings
Add 3 to 5 findings with actual numbers from the completed and checked dashboard. Explain what each number means; do not simply repeat chart titles.
PENDING - Monthly sales trend: include the relevant month(s), values and what the trend indicates.
PENDING - Category or product performance: identify a leading or underperforming category/product and its sales contribution.
PENDING - Order status, returns or cancellations: include the relevant rate/count and its business meaning.
PENDING - Payment method or fulfilment performance: include a numeric comparison.
PENDING - State-level performance: identify an important geographic pattern with supporting figures.
Remove any finding that is not supported by the dataset or dashboard. Use at least three complete, evidence-based findings in the final README.
7. Recommendations
Add 2 to 3 specific actions and connect each one to a finding above.
PENDING - State the action the business should take and cite the finding that supports it.
PENDING - State another practical action and cite the supporting finding.
PENDING - Optional third action, supported by a result from the dashboard.
Recommendations should interpret the results and explain the expected business benefit. Avoid generic advice that is not connected to the analysis.
8. How to use the dashboard
Use the available slicers and filters to narrow the dashboard to the required period, category, product, order status, payment method, fulfilment method or state, depending on which controls are present in the workbook.
KPI cards and charts should update when a connected slicer or filter changes.
Read the labels, units and data labels on the charts when comparing values.
Actual slicers/filters in this workbook: PENDING - replace this line with the exact names of the slicers and filters that are present. Remove any item above that is not available in the workbook.
9. Limitations
PENDING - describe the real limitations of this dataset and dashboard. Examples to consider, only if applicable, include missing or incomplete source fields, a limited date range, lack of cost/profit information, or analysis that is descriptive rather than predictive.
---
Repository contents
```text
amazon-india-sales-dashboard/
├── README.md
├── data/
│   └── Amazon_Sales_Data_India.xlsx
├── dashboard/
│   └── Amazon_India_Dashboard.xlsx
└── screenshots/
    ├── dashboard.png
    └── dashboard.pdf
```
`dashboard.pdf` is recommended by the submission guidelines; the original dataset, working dashboard file, full dashboard screenshot and completed README are required. If your working file is a Power BI file, use `Amazon_India_Dashboard.pbix` instead of the Excel dashboard filename.
