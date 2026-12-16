# Capex Portfolio & Project Execution Dashboards — Power BI

**Client context:** Delivered via Khamsat for a client working on Ma'aden / RAK Phosphate projects.
**Data notice:** All figures, project names and IDs in this repository are **sample data created for demonstration**. No client data is included.

![Execution Summary](<WhatsApp Image 2025-12-22 at 8.43.50 AM.jpeg>)

![Capex Portfolio Overview](<WhatsApp Image 2025-12-17 at 1.16.54 PM.jpeg>)

## The business problem
Project controls teams track dozens of capex projects across sites, each with schedule, cost, quality and safety (EHSS) targets. Reporting was spread across spreadsheets, so management could not see at a glance which projects were on track, where spending deviated from plan, or where safety compliance was slipping.

## What I built
Two executive Power BI reports on one star-schema model:

**1. Capex Portfolio Dashboard**
- Overview: number of capex items, open AFE approved budget, approved budget for the year, annual spending plan, AFEs overdue, YTD spend vs plan.
- Monthly cashflow: planned vs actual spend by month, YTD variance waterfall, spend by capex type (Project / TAM / Spare / Unplanned).
- Filters by business area (Growth, Non-growth, Acid, Gas, Phosphate) and executor.

**2. Execution Summary Dashboard**
- KPIs: total projects, On-Track %, average SPI (schedule), CPI (cost), QPI (quality), EHSS compliance %.
- Project status, phase and location breakdowns.
- Planned vs actual progress (monthly S-curve), EHSS actual vs target trend.
- Ongoing critical projects table with status flags and a concerns & remarks log.
- Slicers: project engineer, project title, area, stage, status.

## Data model
Star schema with `Dim_Project` and `Dim_Date` as shared dimensions and separate monthly/weekly fact tables for cost, schedule, EHSS, QPI and procurement.

![Data model](Model.png)

## My role
- Data modeling from scratch (star schema, relationships)
- Data transformation and cleansing in Power Query (M)
- DAX measures: SPI, CPI, QPI, On-Track %, EHSS compliance/target/variance, YTD planned vs completed
- Report design: navigation, slicers, drill-through, corporate theme

## Tools
Power BI Desktop · Power Query (M) · DAX · Star schema modeling

## More screenshots
![Monthly Cashflow](<WhatsApp Image 2025-12-17 at 1.17.46 PM.jpeg>)
![Execution Summary – schedule & EHSS](<WhatsApp Image 2025-12-22 at 8.44.08 AM.jpeg>)

## Files
- `Executtion Summary Dashboard.rar` — Power BI file (sample data)
- `Model.png` — data model
- 4 report screenshots

