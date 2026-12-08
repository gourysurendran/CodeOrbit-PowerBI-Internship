# SkyMetrics – Airline Operations & Performance Analytics

**CodeOrbit Tech – 2-Month Power BI Internship | Task 06: End-to-End Mini Project**

---

## Project Overview

**SkyMetrics** is an end-to-end Microsoft Power BI Business Intelligence solution analyzing U.S. commercial aviation operations across **29 major airports**, **28 operating carriers**, and **152 consecutive months** (**June 2003 – January 2016**), covering **52,445,768 scheduled flights** and **599,477,135 delay minutes**.

The project demonstrates the complete BI engineering lifecycle—from raw dataset audit and Power Query M data hygiene to a normalized Star + Bridge semantic model in TMDL, 59 validated DAX measures, a 5-page interactive dashboard suite with Drill-Through and Custom Tooltips, comprehensive Word documentation, and actionable operational recommendations.

---

## Problem Statement

Commercial aviation networks face recurring operational disruptions—delays, cancellations, and diversions—that erode on-time reliability and drive cascading turnaround bottlenecks. Without unifying multi-year seasonality, airport congestion profiles, carrier network footprints, and FAA/BTS delay-cause attribution (**Late Aircraft, National Aviation System [NAS], Carrier, Weather, and Security**), operations teams cannot separate systemic airspace bottlenecks from seasonal weather shocks.

---

## Objectives

1. **Audit & Preserve Source Data**: Profile `Dataset/airlines.csv` (4,408 rows, 24 columns) without altering the original file or fabricating unsupported financial/route metrics.
2. **Clean & Standardize in Power Query**: Fix text defects (`"Febuary"` → `"February"`), clamp invalid negative security delay counts (`-1` → `0`), extract geographic hierarchies, and normalize comma-separated carrier lists.
3. **Architect a Star + Bridge Data Model**: Separate `Fact_Flight_Operations` (4,408 rows), `Dim_Airport` (29 rows), `Dim_Date` (5,114 rows, marked Date Table), `Dim_Airline` (28 rows), `Bridge_Airport_Carrier` (54,013 rows), and `_Measures`.
4. **Author Robust DAX Calculations**: Build 59 zero-division-safe measures covering volumes, rates, delay severity, 5 delay causes, YoY/MoM time intelligence, rankings, and conditional formatting.
5. **Deliver an Interactive 5-Page Report**: Design a cohesive Navy & Sky Blue dashboard suite with slicers, cross-filtering, drill-down hierarchies, Drill-Through (`Airport Deep Dive`), and a Custom Report Tooltip.

---

## Dataset Information

- **Source File**: `Dataset/airlines.csv` (Airport-Month grain)
- **Dimensions**: 4,408 rows × 24 columns (0 missing values, 0 duplicate `(Airport.Code, Time.Label)` keys)
- **Coverage**: 29 U.S. airports × 152 months (`2003/06` – `2016/01`)
- **Total Volume**: 52,445,768 flights (`40,793,487` on time | `10,588,018` delayed | `941,364` cancelled | `122,899` diverted)
- **Analytical Scope Integrity**: The source dataset does not include passenger counts, fares/revenue, separate departure delay minutes, or origin-destination route pairs. All analyses and measures are strictly bounded to verified fields present in `airlines.csv`.

---

## Tools & Technologies

- **Microsoft Power BI Desktop** (`PBIP` / `TMDL` Semantic Model + `PBIR-Legacy` Report)
- **Power Query (M)** for reproducible ETL and dimensional decomposition
- **DAX (Data Analysis Expressions)** for KPIs, time intelligence, rankings, and conditional formatting
- **Python (`pandas`, `python-docx`)** for dataset profiling, programmatic PBIP/TMDL validation, and automated documentation

---

## Data Cleaning (Power Query M)

Key transformations implemented in `SkyMetrics.SemanticModel/definition/expressions.tmdl` and table partitions:

- Parameterized file path (`DatasetPath`) using `Csv.Document(..., Encoding=65001, QuoteStyle=QuoteStyle.Csv)` to handle quoted comma-separated carrier strings.
- Enforced explicit `Int64.Type` and `type text` across all 24 columns.
- Trimmed whitespace, uppercased `Airport.Code`, and fixed the spelling error `"Febuary"` → `"February"` in `Time.Month Name`.
- Clamped 2 anomalous negative records (`-1` in `Statistics.# of Delays.Security` for `TPA 2003/09` and `MIA 2008/09`) to `0`.
- Parsed `Airport.Name` into `City`, `State`, `City State`, `Airport Name`, and `Region` (5 U.S. regions).
- Derived `OperationDate` (`#date(Year, Month, 1)`) and composite `AirportMonthKey`, and expanded `Statistics.Carriers.Names` into `Dim_Airline` (28 carriers) and `Bridge_Airport_Carrier` (54,013 rows).

---

## Data Modelling

| Table | Type | Rows | Relationship |
| :--- | :--- | :---: | :--- |
| `Fact_Flight_Operations` | Fact | 4,408 | Many-to-One → `Dim_Airport`, `Dim_Date` |
| `Dim_Airport` | Dimension | 29 | One-to-Many (Single) → `Fact_Flight_Operations` |
| `Dim_Date` | Marked Date Table | 5,114 | One-to-Many (Single) → `Fact_Flight_Operations` |
| `Dim_Airline` | Dimension | 28 | One-to-Many (Single) → `Bridge_Airport_Carrier` |
| `Bridge_Airport_Carrier` | Bridge | 54,013 | Many-to-One (Both) ↔ `Fact_Flight_Operations` |
| `_Measures` | Measure Table | 1 | Houses 59 DAX measures across 8 display folders |

---

## DAX Calculations (59 Measures)

Organized across 8 display folders inside `_Measures.tmdl`:

- **01. Flight Volumes (6)**: `Total Flights`, `On-Time Flights`, `Delayed Flights`, `Cancelled Flights`, `Diverted Flights`, `Avg Flights per Airport-Month`
- **02. Performance Rates (5)**: `On-Time Performance %`, `Delay Rate %`, `Cancellation Rate %`, `Diversion Rate %`, `Disruption Rate %`
- **03. Delay Duration (4)**: `Total Delay Minutes`, `Total Delay Hours`, `Avg Arrival Delay (Min)`, `Avg Delay per Total Flight (Min)`
- **04. Delay Causes – Minutes (11)**: Minutes and Share % for `Late Aircraft`, `NAS`, `Carrier`, `Weather`, `Security`, plus `Weather & Security Share %`
- **05. Delay Causes – Counts & Severity (11)**: Incident counts, average minutes per incident for all 5 causes, and dynamic `Primary Delay Cause`
- **06. Time Intelligence (8)**: `Previous Year Flights`, `Flight Growth YoY %`, `Previous Month Flights`, `Flight Growth MoM %`, `Previous Year OTP %`, `OTP Change YoY (pp)`, `Previous Month OTP %`, `OTP Change MoM (pp)`
- **07. Carrier Footprint & Rankings (9)**: `Airports Tracked`, `Active Carriers Count`, `Carrier Airport-Months`, `Airports Served`, `Avg Carriers per Airport-Month`, `Airport OTP Rank`, `Airport Volume Rank`, `Airline Footprint Rank`, `Airline Host-OTP Rank`
- **08. Dynamic Titles & Formatting (5)**: `Selected Scope Label`, `OTP Status Color`, `Delay Rate Color`, `Dynamic Executive Summary`, `Drillthrough Airport Header`

---

## Dashboard Pages

1. **Page 1 – Executive Overview**: 5 KPI cards, Year→Quarter→Month Flight Volume & OTP % combo trend, Operational Outcome Donut, Top 10 Airports, Top 10 Carriers by footprint, and Executive Insights summary.
2. **Page 2 – Flight Delay Analysis**: 5 Delay KPIs, Monthly Delay Trend, BTS Cause Minutes comparison, Top 12 Delay Rate % airports, and conditionally formatted Airport Delay Severity table.
3. **Page 3 – Airline Performance**: Transparent scope note, 4 Carrier Footprint & Host-Airport KPIs, Host-Airport OTP % comparison, Network Footprint columns, Annual OTP trend by Carrier Category, and interactive Carrier Scorecard.
4. **Page 4 – Airport Analysis**: 4 Airport KPIs, Top 15 Airports Volume bar chart (Drill-Through enabled), Volume vs. Delay Rate % Congestion Scatter Matrix, Top 10 Cancellation Rate airports, and Region→State→Airport drill-down Matrix.
5. **Page 5 – Delay Cause & Insights**: 4 Cause Share KPIs, 100% Stacked Cause Mix trend, Average Severity by Cause, Top 10 Delayed Airports stacked by cause, and 4 actionable operational recommendations.
6. **Hidden Interactive Pages**: `Airport Deep Dive` (Drill-Through on `Airport Code` with Back button) and `Operations Tooltip` (custom 320×200 hover tooltip).

---

## Key Business Insights

- **Overall Reliability**: `77.78%` On-Time Performance, `20.19%` Delay Rate, `1.79%` Cancellation Rate, `0.23%` Diversion Rate, and `56.62` average minutes per delayed flight.
- **Primary Delay Drivers**: **Late Aircraft** generates the largest share of delay minutes (`36.33%` / `217.8M min`), **NAS** triggers the most frequent delays (`4.21M` incidents / `33.15%` min), and **Weather** causes the longest individual delays (`80.25 min/delay`).
- **Hub Performance**: **ATL** leads traffic (`5.09M` flights, `77.43%` OTP); **SLC** (`84.25%` OTP) and **PHX** (`82.42%` OTP) lead reliability; **EWR** (`67.23%` OTP, `29.13%` delay rate) and **LGA** (`69.19%` OTP, `4.07%` cancellation rate) are the most congested; **ORD** leads total cancellations (`144,426`, `3.43%`).
- **Seasonality & Cycles**: Reliability troughed in **2007** (`72.60%` OTP) and peaked in **2012** (`81.80%` OTP). **September** (`83.02%` OTP) is the most reliable month, while **December** (`72.55%` OTP), **February** (`3.34%` cancel rate), and **June–July** (`~61 min` avg delay) represent seasonal stress peaks.

---

## Screenshots

Captured from Power BI Desktop inside `Screenshots/`:

1. `Screenshots/01_Executive_Overview.png`
2. `Screenshots/02_Flight_Delay_Analysis.png`
3. `Screenshots/03_Airline_Performance.png`
4. `Screenshots/04_Airport_Analysis.png`
5. `Screenshots/05_Delay_Cause_Analysis.png`
6. `Screenshots/06_Model_Relationships.png`

---

## Project Structure

```text
Task_06_Airline_Analytics/
│
├── Dataset/
│   └── airlines.csv
│
├── PowerBI_File/
│   ├── SkyMetrics.pbip
│   ├── SkyMetrics.pbix
│   ├── SkyMetrics.Report/
│   └── SkyMetrics.SemanticModel/
│
├── Documentation/
│   ├── SkyMetrics_Project_Report.docx
│   ├── SkyMetrics_DAX_Explanation.docx
│   ├── SkyMetrics_Business_Insights.docx
│   └── SkyMetrics_Data_Dictionary.docx
│
├── Screenshots/
│   ├── 01_Executive_Overview.png
│   ├── 02_Flight_Delay_Analysis.png
│   ├── 03_Airline_Performance.png
│   ├── 04_Airport_Analysis.png
│   ├── 05_Delay_Cause_Analysis.png
│   └── 06_Model_Relationships.png
│
└── README.md
```

---

## Deliverables

- **Power BI Project & Workbook**: `PowerBI_File/SkyMetrics.pbip` (with `SkyMetrics.SemanticModel/` & `SkyMetrics.Report/`) and `PowerBI_File/SkyMetrics.pbix`
- **Documentation Suite**: 4 detailed Word reports in `Documentation/`
- **Visual Captures**: 6 Power BI Desktop screenshots in `Screenshots/`
- **GitHub Documentation**: `README.md`

---

## Conclusion

**SkyMetrics** demonstrates how rigorous data profiling, truthful dimensional modeling, zero-safe DAX engineering, and executive-ready Power BI visual design turn raw aviation operational logs into clear, actionable punctuality intelligence.
