# Pharmacy Sales Analysis Dashboard | Power BI

## Project Overview

The **Pharmacy Sales Analysis Dashboard** is an interactive Power BI report designed to explore sales performance across time, geography, sales channels, distributors, customers, products, and sales teams.

The report brings sales-related information into three focused pages. Users can apply available time filters and interact with charts, maps, and tables to examine performance from different business perspectives.

> **Project file:** `pharmadashboard.pbi (1).pbix`

## Dashboard Pages

### 1. Executive Summary

Provides a high-level view of sales performance.

**Analysis included:**
- Total Sales KPI.
- Year-wise sales performance with channel breakdown.
- Sales trend by year.
- Month-wise sales analysis.
- Sales distribution by sub-channel.
- Country-level and city-level geographic sales views.
- Product class, product name, and city sales summaries.
- Year slicer for filtering the report.

**Purpose:** Help users understand overall sales performance, identify time-based trends, and explore geographic and channel-level distribution.

### 2. Distributor & Analysis Report

Focuses on distributor and customer performance.

**Analysis included:**
- Sales by distributor.
- Sales by customer.
- Geographic sales distribution by city.
- Distributor sales across countries in a matrix-style table.
- Sales contribution by channel.
- Sales contribution by sub-channel.

**Purpose:** Compare distributor and customer contributions and explore how sales are distributed across countries and sales channels.

### 3. Sales Team Performance Report

Focuses on sales team and product performance.

**Analysis included:**
- Month and year slicers.
- Sales by sales team, segmented by product class.
- Product-wise sales by sales team in a matrix.
- Top 3 products by Total Sales, split by sales team.
- Sales team performance cards with manager information available in the visual tooltip.

**Purpose:** Compare team performance, understand product contributions, and review the leading products by sales.

## Data Model: Tables and Fields Used

The report's visual definitions reference the following tables and fields:

| Table | Fields referenced in the report |
|---|---|
| `FACT-sales` | Total Sales, Year |
| `DIM-channel` | Channel, Total Sales Full |
| `DIM-subchannel` | Sub-channel |
| `DIM-country` | Country |
| `DIM-city` | City |
| `DIM-month` | Month |
| `DIM-distributor` | Distributor |
| `DIM-customer` | Customer Name |
| `DIM-product` | Product Name, Product Class |
| `DIM-sales-team` | Sales Team, Manager |

The names above are taken from the report's visual field references. The PBIX inspection does not establish the original source system, full column definitions, relationship cardinality, or the complete transformation logic.

## Key Measures Referenced

The report uses these model measures:

- **Total Sales** – used across KPI cards, charts, maps, and tables to analyze sales.
- **Total Sales Full** – used in product, product-class, and city summary cards.

The DAX definitions and formatting expressions for these measures are not documented here because they could not be verified from the report's visual definitions alone.

## Power BI Features Used

- KPI / Card visuals
- Clustered column chart
- Clustered bar chart
- Line chart
- Donut chart
- Map visuals
- Matrix / Table visuals
- Year and month slicers
- Top N filtering (Top 3 products)
- Cross-filtering and visual interactions
- Report-level visual formatting and themes

## How to Use the Dashboard

1. Download or clone this repository.
2. Open the `.pbix` file using **Microsoft Power BI Desktop**.
3. Go to the required report page:
   - Executive Summary
   - distributer & Analysis Report
   - Sales Team Performance Report
4. Use the Year and Month slicers where available.
5. Select chart segments, bars, map locations, or table values to explore related sales data across visuals.
6. Use the report's visual interactions to compare performance across categories.

**Note:** Data refresh may require the original data source and appropriate credentials. The source connection details were not confirmed during this PBIX inspection.

## Repository Structure

```text
Pharmacy-Sales-Analysis/
pharmadashboard.pbi (1).pbix
 README.md
```

You can rename the PBIX file to a cleaner project filename before uploading, for example:

`Pharmacy_Sales_Analysis.pbix`

If you rename it, update the filename in this README as well.

## Tools & Technologies

- Microsoft Power BI Desktop
- Power Query (listed as a relevant Power BI capability; specific transformation steps were not verified)
- DAX measures (measure names are referenced in the report; formulas were not verified)
- Data visualization and interactive reporting

## Project Objectives

- Monitor overall sales performance.
- Analyze sales trends over time.
- Compare sales across distributors and customers.
- Explore country-wise and city-wise sales distribution.
- Understand channel and sub-channel contributions.
- Evaluate sales team performance.
- Identify top-performing products.

## Notes and Limitations

- This README documents the report pages, visual types, and field references found in the supplied PBIX.
- Actual sales values, business findings, and recommendations are not stated because they depend on the underlying report data.
- The original data source, data cleaning steps, refresh configuration, table relationships, and DAX formulas were not independently verified.
- The report contains three pages with 23 visuals in total.

---

**Project:** Pharmacy Sales Analysis Dashboard  
**File Format:** Power BI Desktop (`.pbix`)  
**Created by Mahi**
