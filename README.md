# CodeOrbit-PowerBI-Internship

**Power BI Internship Projects and Data Analytics Reports – CodeOrbit Tech**

A collection of six Power BI projects, interactive dashboards, and data analysis tasks completed as part of the **CodeOrbit Tech – 2 Month Power BI Internship**.

## About the Internship

This internship focused on developing practical skills in Microsoft Power BI, data cleaning, data visualization, business intelligence, DAX calculations, data modelling, and report development through hands-on projects.

## Tools & Technologies

- Microsoft Power BI Desktop
- Power Query Editor
- DAX (Data Analysis Expressions)
- Microsoft Excel
- GitHub
- Power BI Project (PBIP)
- Power BI Report (PBIX)

## Internship Tasks

All six internship tasks have been completed.

| Task | Project | Status |
|---|---|---|
| 01 | Data Import & Cleaning in Power BI | Completed |
| 02 | Basic Dashboard Creation | Completed |
| 03 | DAX Calculations Practice | Completed |
| 04 | Sales/Business Performance Report | Completed |
| 05 | Interactive Dashboard with Drill-Through | Completed |
| 06 | SkyMetrics – Airline Operations & Performance Analytics | Completed |

## Repository Structure

```text
CodeOrbit-PowerBI-Internship/
│
├── Task_01_Data_Cleaning/
│   ├── Dataset/
│   ├── PowerBI_File/
│   ├── Documentation/
│   ├── Screenshots/
│   └── README.md
│
├── Task_02_Basic_Dashboard/
│   ├── Dataset/
│   ├── PowerBI_File/
│   ├── Documentation/
│   ├── Screenshots/
│   └── README.md
│
├── Task_03_DAX_Calculations/
│   ├── Datasets/
│   ├── PowerBI_File/
│   ├── Documentation/
│   ├── Screenshots/
│   └── README.md
│
├── Task_04_Business_Performance/
│   ├── Dataset/
│   ├── PowerBI_File/
│   ├── Documentation/
│   ├── Screenshots/
│   └── README.md
│
├── Task_05_Drill_Through_Dashboard/
│   ├── Dataset/
│   ├── PowerBI_File/
│   ├── Screenshots/
│   └── README.md
│
├── Task_06_Airline_Analytics/
│   ├── Dataset/
│   │   └── airlines.csv
│   ├── PowerBI_File/
│   │   ├── SkyMetrics.pbip
│   │   ├── SkyMetrics.SemanticModel/
│   │   └── SkyMetrics.Report/
│   ├── Documentation/
│   │   ├── SkyMetrics_Project_Report.docx
│   │   ├── SkyMetrics_DAX_Explanation.docx
│   │   ├── SkyMetrics_Business_Insights.docx
│   │   └── SkyMetrics_Data_Dictionary.docx
│   ├── Screenshots/
│   └── README.md
│
└── README.md
```

## Datasets

### Sample Superstore Dataset

Used in Tasks 01–05 for data cleaning, sales analysis, DAX calculations, dashboard creation, and interactive reporting.

The dataset contains sales-related information such as orders, customers, products, regions, quantities, discounts, and profits.

### CORGIS Airlines Dataset

Used in Task 06 for airline operations and performance analytics.

The dataset contains 4,408 records and 24 columns covering airline operations across 29 US airports and 28 carriers, from June 2003 to January 2016.

It includes information about:

- Flight volumes
- On-time flights
- Delayed flights
- Cancelled flights
- Diverted flights
- Delay causes and delay minutes

## Completed Projects

### Task 01 – Data Import & Cleaning

**Status: Completed**

- Imported the Sample Superstore dataset into Power BI.
- Used Power Query Editor to inspect the dataset.
- Checked column data types and data quality.
- Reviewed the applied transformation steps.
- Saved the Power BI report and supporting documentation.

### Task 02 – Basic Dashboard Creation

**Status: Completed**

Created a Superstore Sales Performance Dashboard.

- Added KPI cards for Total Sales and Total Profit.
- Created visualizations for category, region, segment, month, and ship mode.
- Identified the Top 5 Best-Selling Products.
- Added Region and Category slicers for interactive filtering.

### Task 03 – DAX Calculations Practice

**Status: Completed**

- Created a dedicated Date table covering 2023–2026.
- Established a relationship between the Date table and Orders table.
- Marked the Date table for time-intelligence calculations.
- Created and formatted six DAX measures:
  - Total Sales
  - Total Profit
  - Profit Margin
  - Average Order Value
  - Previous Year Sales
  - Sales Growth (YoY)
- Practised DAX aggregation, filter context, and time-intelligence functions.
- Prepared supporting documentation explaining the DAX calculations.

### Task 04 – Sales/Business Performance Report

**Status: Completed**

Developed a multi-page business performance report using Power BI and the Sample Superstore dataset.

**Data Preparation**

- Imported the Orders, People, and Returns datasets.
- Used Power Query Editor for data cleaning and transformation.
- Corrected source navigation issues and resolved Power BI refresh errors.
- Preserved the existing transformations and data model.

**DAX Calculations**

- Developed 14 DAX measures for business performance analysis.

**Dashboard Pages**

Created four report pages:

1. **Executive Overview** – Overall business performance and key metrics.
2. **Sales Trend Analysis** – Sales trends and business performance over time.
3. **Product & Category Performance** – Product and category-level analysis.
4. **Regional Performance** – Comparison of business performance across regions.

**Deliverables**

- Power BI business performance report.
- Four dashboard pages.
- DAX calculations.
- Supporting project documentation.
- Dashboard screenshots.

### Task 05 – Interactive Dashboard with Drill-Through

**Status: Completed**

Developed an interactive Power BI dashboard using the Sample Superstore dataset.

**Data Import and Preparation**

- Imported Orders, People, and Returns tables.
- Used Power Query Editor for data cleaning and transformation.
- Corrected column headers and data types.
- Established relationships between Orders, People, Returns, and Date tables.

**DAX Calculations**

Created the following DAX measures:

- Total Sales
- Total Profit
- Total Orders
- Profit Margin
- Average Order Value
- Previous Year Sales
- Sales Growth (YoY)

**Dashboard Visualizations**

- KPI cards displaying key business metrics.
- Year-wise sales analysis.
- Sales growth (YoY) analysis.
- Profit analysis by category.
- Sales analysis by region.
- Interactive slicers for filtering dashboard data.

**Drill-Through Functionality**

- Created a separate Product Details report page.
- Configured product-level drill-through using Product Name.
- Enabled navigation from the main dashboard to the Product Details page.
- Added a Back button to return to the main dashboard.
- Verified drill-through navigation between the two report pages.

**Deliverables**

- Power BI report (`.pbix`).
- Main Dashboard screenshot.
- Product Details screenshot.
- Model Relationships screenshot.
- Task-specific README documentation.

### Task 06 – Mini Project: SkyMetrics

**Project Title: SkyMetrics – Airline Operations & Performance Analytics**

**Status: Completed**

SkyMetrics is an end-to-end Business Intelligence project developed using Microsoft Power BI. It focuses on analysing airline operational performance, flight delays, airline efficiency, airport activity, and delay causes.

**Dataset Preparation**

- Used the CORGIS Airlines dataset.
- Imported 4,408 records containing 24 columns.
- Analysed airline operations across 29 US airports and 28 carriers.
- Cleaned and transformed the dataset using Power Query.
- Corrected inconsistent month labels.
- Handled invalid negative security-delay values.
- Created a structured data model for analysis.

**Data Modelling**

Developed a semantic model containing:

- Fact_Flight_Operations
- Dim_Airport
- Dim_Date
- Dim_Airline
- Bridge_Airport_Carrier
- _Measures

The model includes relationships, a dedicated Date table, and organised DAX measure display folders.

**DAX Calculations**

- Developed 59 DAX measures.
- Organised measures into eight display folders.
- Created calculations to analyse flight operations, delays, cancellations, diversions, airline performance, and airport performance.

**Dashboard Pages**

The Power BI report contains five main dashboard pages:

1. **Executive Overview** – Overall airline operational performance and key metrics.
2. **Flight Delay Analysis** – Analysis of flight delays and operational trends.
3. **Airline Performance** – Comparison of airline operational performance.
4. **Airport Analysis** – Airport-level flight activity and performance.
5. **Delay Cause & Insights** – Analysis of different causes of flight delays.

**Advanced Power BI Features**

- Airport Deep Dive drill-through page.
- Operations Tooltip page.
- Interactive page navigation.
- Drill-down hierarchies.
- Custom report theme.
- Interactive visualizations and filtering.
- Structured semantic model.

**Documentation**

Prepared supporting project documentation:

- SkyMetrics Project Report.
- DAX Explanation.
- Business Insights.
- Data Dictionary.

**Deliverables**

- Power BI Project file (`.pbip`).
- Power BI Report (`.pbix`).
- Semantic Model.
- Airline dataset.
- Project documentation.
- Dashboard screenshots.

## Skills Developed

- Importing datasets into Power BI.
- Cleaning and transforming data using Power Query.
- Understanding data quality and data types.
- Creating interactive dashboards and visualizations.
- Developing DAX measures.
- Working with Date tables and relationships.
- Applying time-intelligence calculations.
- Building structured data models.
- Analysing business performance and trends.
- Building multi-page reports with drill-through functionality.
- Developing end-to-end Business Intelligence solutions.

## Internship Details

**Organization:** CodeOrbit Tech  
**Internship Track:** Power BI  
**Duration:** 2 Months  
**Tasks Completed:** 6/6

---

*This repository documents my learning journey, practical projects, dashboards, and skills developed during the CodeOrbit Tech Power BI Internship.*
