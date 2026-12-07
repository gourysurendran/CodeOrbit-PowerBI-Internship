# Task 04 – Sales & Business Performance Report

## Project Overview
This project completes **Task 04 (Sales / Business Performance Report)** for the **CodeOrbit Power BI Internship**. Built from scratch using the **Sample Superstore** dataset (`2023–2026`), it delivers a clean star-schema Power BI semantic model, **14 DAX measures** (including YoY and MoM time intelligence), a **4-page interactive dashboard** (`Executive Overview`, `Sales Trend Analysis`, `Product & Category Performance`, and `Regional Performance`), and full technical and analytical documentation.

---

## Objectives
- Ingest, clean, and normalize the Sample Superstore dataset (`Orders`, `People`, `Returns`) using Power Query (M).
- Build an efficient star-schema data model with a dedicated, properly sorted `Date` table (`1:*` single-direction relationships).
- Engineer and validate core financial, order, quantity, discount, and time-intelligence DAX measures (`YoY` and `MoM`).
- Design a cohesive, executive-ready 4-page Power BI report highlighting trends, top/bottom performers, category profitability, and regional performance.
- Document methodology, DAX formulas, and verified data-backed business insights for GitHub submission.

---

## Dataset Information
- **Source File:** `Dataset/sample_-_superstore.xls` (copied from `Task_03_DAX_Calculations/Datasets/sample_-_superstore.xls` without modifying the original)
- **Worksheets Used:**
  - `Orders`: `10,194` line items (`9,994` United States + `200` Canada) across `5,111` distinct orders (`Order ID`), `804` customers, `1,862` Product IDs (`1,849` distinct Product Names), `3` Categories, `17` Sub-Categories, `3` Segments, `4` Regions, and `4` Ship Modes.
  - `People`: `4` regional managers (`West`: Sadie Pawthorne, `East`: Chuck Magee, `Central`: Roxanne Rodriguez, `South`: Fred Suzuki).
  - `Returns`: `296` distinct returned orders (`800` order lines totaling `$180,504.28` in sales).
- **Date Range:** `Order Date` spans `2023-01-03` to `2026-12-30` (`Ship Date` spans `2023-01-07` to `2027-01-05`).
- **Data Quality:** `0` null values, `0` duplicate `Row ID`s, and `100%` referential match on `Region` and returned `Order ID`s.

---

## Tools & Technologies
- **Microsoft Power BI Desktop (PBIP / PBIR / TMDL)** – Power Query M transformations, star-schema modeling, DAX measures, and multi-page report design
- **DAX (Data Analysis Expressions)** – Calculated `Date` table (`CALENDAR`, `ADDCOLUMNS`), `CALCULATE`, `SAMEPERIODLASTYEAR`, `PREVIOUSMONTH`, `DIVIDE`, `DISTINCTCOUNT`, `HASONEVALUE`
- **Power Query (M)** – Type normalization (`Postal Code` mixed int/text standardized to `text`), whitespace trimming, blank-key filtering, and dimension deduplication
- **Python (`pandas`, `xlrd`, `python-docx`)** – Dataset auditing, metric verification, PBIP validation, and Word report generation

---

## Data Preparation & Data Model
- **Power Query Cleaning:**
  - Promoted headers across `Orders`, `People`, and `Returns`.
  - Converted `Postal Code` (mixed integer US ZIPs and string Canadian codes) to `type text`; enforced `type date` on `Order Date` and `Ship Date`, `type number` on `Sales`, `Discount`, and `Profit`, and `Int64.Type` on `Row ID` and `Quantity`.
  - Applied `Text.Trim` across text attributes, filtered out blank/null `Order ID` rows, and applied `Table.Distinct` on `People[Region]` and `Returns[Order ID]`.
- **Star-Schema Relationships (`1:*`, single-direction):**
  - `Date[Date]` $\rightarrow$ `Orders[Order Date]` (with `Date` marked as a Time/Date table and auto time intelligence disabled)
  - `People[Region]` $\rightarrow$ `Orders[Region]`
  - `Returns[Order ID]` $\rightarrow$ `Orders[Order ID]`

---

## DAX Measures

| # | Measure Name | DAX Formula Summary | Format | Overall / Latest Verified Value |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Total Sales** | `SUM(Orders[Sales])` | `$#,0.00` | `$2,326,534.35` |
| 2 | **Total Profit** | `SUM(Orders[Profit])` | `$#,0.00` | `$292,296.81` |
| 3 | **Total Orders** | `DISTINCTCOUNT(Orders[Order ID])` | `#,0` | `5,111` |
| 4 | **Profit Margin** | `DIVIDE([Total Profit], [Total Sales], 0)` | `0.00%` | `12.56%` |
| 5 | **Average Order Value** | `DIVIDE([Total Sales], [Total Orders], 0)` | `$#,0.00` | `$455.20` |
| 6 | **Total Quantity Sold** | `SUM(Orders[Quantity])` | `#,0` | `38,654` |
| 7 | **Previous Year Sales** | `CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))` | `$#,0.00` | `$613,933.58` *(for 2026)* |
| 8 | **Sales Growth (YoY)** | `(CurrentSales - PriorSales) / PriorSales` with `HASONEVALUE('Date'[Year])` | `0.00%` | `+21.44%` *(2026 vs. 2025)* |
| 9 | **Previous Month Sales** | `CALCULATE([Total Sales], PREVIOUSMONTH('Date'[Date]))` | `$#,0.00` | `$118,454.51` *(for Dec 2026)* |
| 10 | **Sales Growth (MoM)** | `(CurrentSales - PriorSales) / PriorSales` with `HASONEVALUE('Date'[Year-Month])` | `0.00%` | `-28.09%` *(Dec vs. Nov 2026)* |
| 11 | **Average Discount** | `AVERAGE(Orders[Discount])` | `0.00%` | `15.54%` |
| 12 | **Previous Year Profit** | `CALCULATE([Total Profit], SAMEPERIODLASTYEAR('Date'[Date]))` | `$#,0.00` | `$82,665.20` *(for 2026)* |
| 13 | **Profit Growth (YoY)** | `(CurrentProfit - PriorProfit) / ABS(PriorProfit)` | `0.00%` | `+16.04%` *(2026 vs. 2025)* |
| 14 | **Returned Orders** | `CALCULATE([Total Orders], Returns[Returned] = "Yes")` | `#,0` | `296` |

---

## Dashboard Features (4 Pages, 62 Visuals)

All four pages share a consistent Fluent 2 theme, an on-canvas **Page Navigator** bar for one-click page switching, synchronized dropdown slicers, cross-filtering, drill-down hierarchies, and multi-metric enhanced tooltips:

1. **Page 1 – Executive Overview (`16` visuals):**
   - Page Navigator, `Year`/`Region`/`Category` slicers, Executive Takeaway card, 5 KPI cards (`Total Sales`, `Total Profit`, `Total Orders`, `Profit Margin`, `Average Order Value`), Monthly Sales & Profit combo chart, Category Sales Donut chart, Regional Sales bar chart (with `Region -> State/Province -> City` drill-down), Customer Segment Sales vs. Profit column chart, and Category Performance Summary table.
2. **Page 2 – Sales Trend Analysis (`16` visuals):**
   - Page Navigator, `Year`/`Region`/`Category` slicers, Trend Insight card, 5 KPI cards (`Total Sales`, `Previous Year Sales`, `Sales Growth (YoY)`, `Sales Growth (MoM)`, `Total Quantity Sold`), 48-month Sales & Profit trend line chart, Yearly Sales vs. Previous Year Sales comparison chart, Seasonal Sales Pattern by Month column chart, MoM Growth column chart, and Annual Growth & Performance Breakdown table.
3. **Page 3 – Product & Category Performance (`15` visuals):**
   - Page Navigator, `Year`/`Region`/`Category` slicers, Product Insight card, 4 KPI cards (`Total Sales`, `Total Profit`, `Total Quantity Sold`, `Average Discount`), **Top 10 Products by Sales** bar chart, **Profit by Sub-Category** bar chart highlighting loss-makers, Category Sales vs. Profit column chart (with `Category -> Sub-Category` drill-down), **Top 10 Loss-Making Products** table, and Sub-Category Profitability & Discount Breakdown table.
4. **Page 4 – Regional Performance (`15` visuals):**
   - Page Navigator, `Year`/`Category`/`Segment` slicers, Regional Insight card, 4 KPI cards (`Total Sales`, `Total Profit`, `Profit Margin`, `Average Discount`), Sales & Profit by Region column chart (with `Region -> State/Province` drill-down), Regional Profit Margin vs. Average Discount combo chart, Regional Sales by Category clustered bar chart, Regional Profitability Scorecard (with Regional Managers from `People`), and State/Province Performance table sorted by profit.

---

## Key Findings
- **Multi-Year Growth:** After a `-4.26%` revenue dip in 2024 (`$472,993.03`), sales rebounded `+29.80%` in 2025 (`$613,933.58`) and `+21.44%` in 2026 (`$745,567.53`), while profit grew steadily every year (`+85.60%` from 2023 to 2026).
- **Strong Seasonality:** Demand peaks in **November** (`$352,665.99`, peaking in Nov 2026 at `$118,454.51`), **December** (`$330,218.18`, highest profit `$44,229.85`), and **September** (`$308,883.67`), with recurring Q1 **March** spikes (`$210,672.09`) and **January–February** troughs.
- **Category & Sub-Category Polarity:** **Technology** is both the top revenue (`$839,893.28`, `36.10%`) and top profit (`$146,543.38`, `50.14%`, `17.45%` margin) category. **Furniture** lags badly at `2.61%` margin (`$19,730.00` profit on `$754,747.76` sales) due to losses in **Tables** (`-$17,753.21`) and **Bookcases** (`-$3,632.07`), alongside **Supplies** (`-$1,171.39`).
- **Top & Loss-Making Products:** **Canon imageCLASS 2200 Advanced Copier** leads all products (`$61,599.82` sales, `$25,199.93` profit), while **302 of 1,849 products** are unprofitable, led by **Cubify CubeX 3D Printer Double Head Print** (`-$8,879.97` profit at `53.33%` avg discount).
- **Regional Divide & Discount Impact:** **West** is the strongest region (`$739,813.61` sales, `$110,798.82` profit, `14.98%` margin). **South** has the lowest sales (`$391,721.91`) yet beats **Central** in profit (`$46,749.43` vs. `$39,865.31`), because Central's `24.10%` average discount—driven by Texas (`-$25,729.36`) and Illinois (`-$12,607.89`)—compresses its margin to `7.92%`. Across the dataset, discounts above `20%` generate `-$136,020.69` in combined net losses.

---

## Deliverables & Screenshots

- **Dataset:** `Dataset/sample_-_superstore.xls`
- **Power BI Project & Report:**
  - `PowerBI_File/PBIP_Working/Task_04_Business_Performance.pbip` (TMDL semantic model + 4-page PBIR report)
  - `PowerBI_File/Task_04_Business_Performance.pbix` *(final Power BI Desktop file saved from the PBIP project)*
- **Documentation:**
  - `Documentation/Task_04_Analysis_Report.docx` – End-to-end project, modeling, and visualization report
  - `Documentation/Task_04_DAX_Explanation.docx` – Complete DAX formula reference and verified outputs
  - `Documentation/Key_Business_Findings.docx` – Data-backed findings, tables, and strategic recommendations
- **Screenshots (`Screenshots/`):**
  - `01_Executive_Overview.png` – Executive Overview dashboard page
  - `02_Sales_Trend_Analysis.png` – Sales Trend Analysis dashboard page
  - `03_Product_Category_Performance.png` – Product & Category Performance dashboard page
  - `04_Regional_Performance.png` – Regional Performance dashboard page
  - `05_Model_Relationships.png` – Star-schema data model relationships view

---

## Repository Structure

```text
Task_04_Business_Performance/
├── Dataset/
│   └── sample_-_superstore.xls
├── PowerBI_File/
│   ├── PBIP_Working/
│   │   ├── Task_04_Business_Performance.pbip
│   │   ├── Task_04_Business_Performance.Report/
│   │   └── Task_04_Business_Performance.SemanticModel/
│   └── Task_04_Business_Performance.pbix
├── Documentation/
│   ├── Task_04_Analysis_Report.docx
│   ├── Task_04_DAX_Explanation.docx
│   └── Key_Business_Findings.docx
├── Screenshots/
│   ├── 01_Executive_Overview.png
│   ├── 02_Sales_Trend_Analysis.png
│   ├── 03_Product_Category_Performance.png
│   ├── 04_Regional_Performance.png
│   └── 05_Model_Relationships.png
└── README.md
```

---

## Conclusion
This project delivers an end-to-end business intelligence solution for Superstore sales and profitability analysis, pairing a validated star-schema Power BI model and 14 DAX measures with actionable commercial recommendations around discount governance, SKU rationalization, seasonal planning, and regional margin recovery.
