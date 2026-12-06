# Task 3 – DAX Calculations Practice

## Project Introduction
This project completes **Task 3 (DAX Calculations Practice)** for the **CodeOrbit Power BI Internship**. Built from scratch in **Microsoft Power BI Desktop** (independent of Task 1 and Task 2), it models the Superstore `Orders` dataset alongside a dedicated DAX `Date` table to calculate core financial KPIs and Year-over-Year (YoY) growth on the **DAX Analysis** dashboard.

---

## Objectives
- Build a fresh Power BI Desktop data model from `Datasets/sample_-_superstore.xls` (`Orders` sheet).
- Create and configure a calculated `Date` table (`Date`, `Year`, `Month Number`, `Month Name`, `Quarter`) with proper sorting, **Mark as date table**, and an active `1:*` relationship to `Orders[Order Date]`.
- Write, format, and verify five core DAX measures (plus a `Previous Year Sales` helper measure).
- Design a clean, interactive **DAX Analysis** dashboard page with KPI cards, trend/growth charts, category/region visuals, and a summary table.
- Document all DAX formulas, methodology, and verified analytical findings.

---

## Dataset Details
- **Source File:** `Datasets/sample_-_superstore.xls` (sheets: `Orders`, `People`, `Returns`)
- **Table Used:** `Orders`
- **Row Count:** `10,194` rows (`9,994` United States + `200` Canada; resolving the `9,994` vs. `10,194` comparison) across `5,111` distinct orders (`Order ID`)
- **Columns:** `21` columns, `0` missing/null values, `0` duplicate `Row ID`s
- **Date Range:** `Order Date` spans `2023-01-03` to `2026-12-30` (`Ship Date` spans `2023-01-07` to `2027-01-05`)

---

## Tools Used
- **Microsoft Power BI Desktop** – Data modeling, Power Query type checks, DAX measures, and report design
- **DAX (Data Analysis Expressions)** – Calculated `Date` table, `SUM`, `DISTINCTCOUNT`, `DIVIDE`, `CALCULATE`, `SAMEPERIODLASTYEAR`, `HASONEVALUE`
- **Python (`pandas`, `xlrd`, `python-docx`)** – Dataset auditing, metric verification, and Word documentation generation

---

## DAX Measures

| Measure | DAX Expression Summary | Format | Overall Verified Value |
| :--- | :--- | :--- | :--- |
| **Total Sales** | `SUM(Orders[Sales])` | Currency (`$`) | `$2,326,534.35` |
| **Total Profit** | `SUM(Orders[Profit])` | Currency (`$`) | `$292,296.81` |
| **Profit Margin** | `DIVIDE([Total Profit], [Total Sales], 0)` | Percentage (`%`) | `12.56%` |
| **Average Order Value** | `DIVIDE([Total Sales], DISTINCTCOUNT(Orders[Order ID]), 0)` | Currency (`$`) | `$455.20` |
| **Previous Year Sales** *(Helper)* | `CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))` | Currency (`$`) | Prior-year sales per year |
| **Sales Growth (YoY)** | `DIVIDE(CurrentSales - PriorSales, PriorSales)` using `[Previous Year Sales]` & `HASONEVALUE('Date'[Year])` | Percentage (`%`) | `+21.44%` (2026 vs. 2025) |

---

## Dashboard Features (`DAX Analysis`)
1. **Five KPI Cards:** `Total Sales`, `Total Profit`, `Profit Margin`, `Average Order Value`, and `Sales Growth (YoY)`.
2. **Sales Trend by Year:** Line chart displaying annual revenue progression (`2023–2026`).
3. **Profit by Category:** Column/bar chart comparing `Technology`, `Office Supplies`, and `Furniture`.
4. **Sales by Region:** Bar/column chart comparing `West`, `East`, `Central`, and `South`.
5. **Year-over-Year Sales Growth Visual:** Column chart visualizing annual `Sales Growth (YoY)` (`2024: -4.26%`, `2025: +29.80%`, `2026: +21.44%`).
6. **DAX Measures Summary Table:** Interactive table listing `Year` alongside all five core measures and `Previous Year Sales`.

---

## Folder Structure

```text
Task_03_DAX_Calculations/
├── Datasets/
│   └── sample_-_superstore.xls
├── PowerBI_File/
│   └── Task_03_DAX_Calculations.pbix
├── Documentation/
│   ├── Task_03_DAX_Explanation.docx
│   ├── Task_03_Summary.docx
│   └── README.md
└── Screenshots/
```

---

## Instructions to Open the PBIX
1. Open **Microsoft Power BI Desktop**.
2. Select **File > Open report > Browse this device**.
3. Open `Task_03_DAX_Calculations/PowerBI_File/Task_03_DAX_Calculations.pbix`.
4. View the **DAX Analysis** page to interact with KPIs, charts, and tables.
5. Open **Model view** (left sidebar) to inspect the `Date[Date] -> Orders[Order Date]` (`1:*`) relationship, and click any measure in the **Data** pane to inspect its DAX formula.
6. If you refresh data, keep `Datasets/sample_-_superstore.xls` in its folder (or update the path via **Home > Transform data > Data source settings**).
