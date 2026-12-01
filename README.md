# Car Sales Dashboard — Power BI

An interactive one-page Power BI report that summarizes car sales performance by year, customer segment, brand, and dealer region. It is designed for sales managers and business stakeholders who need a fast, filterable view of revenue and customer activity.

## Overview

The report brings the main sales KPIs, trends, and rankings onto a single page. Two slicers — **Year** and **Dealer Region** — filter every visual, so the dashboard can move from a company-wide summary to a regional view in a few clicks.

## Key metrics

| Metric | Description | Snapshot |
|---|---|---|
| **Total Sales** | Overall sales value in the model | ≈ $19.86B |
| **Customers** | Number of distinct customers | 3,022 |
| **Unique Orders** | Number of distinct orders | 23,906 |
| **AOV** | Average order value (Total Sales ÷ Unique Orders) | ≈ $830.8K |

> Snapshot values come from the saved report model and will change when filters are applied or the data is refreshed.

## Dashboard visuals

| Visual | Type | What it shows |
|---|---|---|
| **Income by Year** | Line chart | Sales trend across years (2022–2023). |
| **Income by Gender** | Donut chart | Revenue split between customer genders. |
| **Income by Region** | Area chart | Revenue across the seven dealer regions. |
| **Top 5 Companies** | Bar chart | Brands ranked by total revenue. |
| **Top 10 Customers** | Funnel chart | Highest-value customers by revenue. |
| **Year / Dealer Region** | Slicers | Interactive filters for the whole page. |

## Key insights

- Revenue grew **17.9% year over year**, from **$9.11B in 2022** to **$10.75B in 2023**.
- **Austin ($3.40B)** and **Janesville ($3.19B)** are the strongest regions; **Middletown ($2.58B)** is the smallest.
- **Chevrolet ($1.45B)**, **Dodge ($1.39B)**, and **Ford ($1.31B)** lead brand revenue; **Mitsubishi ($1.06B)** trails the group.
- The **top 10 customers** generate about **$667M**, led by **Emma ($78.3M)** and **Lucas ($74.5M)**.

## Data model

The report uses a small star-style model:

| Table | Role | Contents |
|---|---|---|
| `Fact System Orders` | Fact | One row per order; customer, gender, company, dealer region, annual income, and related order fields. |
| `Dim-calendar` | Dimension | Calendar table used for the year trend and year slicer. |
| `Key Measures` | Measures | DAX measures for Total Sales, Customers, Unique Orders, and AOV. |

`Fact System Orders` is related to `Dim-calendar`, while `Key Measures` is a dedicated measure table that keeps the DAX definitions separate from the data tables.

## Measures

| Measure | Purpose |
|---|---|
| `01.Total Sales` | Sum of the sales/income value used by the report. |
| `02.Customer#` | Distinct count of customers. |
| `03.unique orders` | Distinct count of orders. |
| `04.AOV` | Total Sales divided by unique orders. |

## How to use

1. Open `powerbi_project.pbix` in **Power BI Desktop**.
2. Use the **Year** and **Dealer Region** slicers to filter the page.
3. Click a bar, slice, or data point to cross-filter the other visuals.
4. Clear a slicer with the eraser icon (or Ctrl+click the selected value) to return to the full view.
5. The model is imported, so the saved data is available on open; refresh only if the source file and credentials are configured.

## Tools

- Microsoft Power BI Desktop (report built with the 2026.05 release)
- Power Query for data preparation
- DAX for KPIs and aggregations

## Project files

- `powerbi_project.pbix` — the Power BI report and data model.
- `README.md` — project documentation.
- `Car_Sales_BI_Report.doc` — supporting written analysis with the full pivot breakdown.

## Notes

- "Income" in the visuals is based on the **Annual Income** field in the dataset; all values are affected by the active slicers.
- The report is a single overview page. Model-level, dealer-level, and other detailed breakdowns are covered in the supporting analysis document.
