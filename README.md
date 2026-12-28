# Sales Performance Dashboard

An interactive Power BI report for exploring sales, profit, order volume, and customer mix across regions. The project demonstrates a business-intelligence workflow using Power BI Desktop, Power Query, DAX, and MySQL.

[**Download the Power BI report (.pbix)**](https://github.com/gurusumiran25/Sales-Performance-Dashboard/raw/main/SalesPerformance_Dashboard.pbix) · [View repository](https://github.com/gurusumiran25/Sales-Performance-Dashboard)

## Executive overview

The report is designed to help a sales or operations team move from headline KPIs to useful comparisons:

- Track total sales, total profit, total quantity, and order count.
- Compare sales and profit performance across regions.
- Understand how customer types contribute to sales.
- Use report filters and slicers to investigate segments and patterns that may need follow-up.

This is a portfolio demonstration. The repository does not currently include the source dataset or database setup, so the report's figures should not be treated as independently reproducible or as verified business results.

## Business questions

1. Which regions contribute most to sales and profit?
2. Do regional sales and profit patterns move together?
3. Which customer types account for the largest share of sales?
4. How do order volume and quantity provide context for revenue performance?
5. Which segments should a business team investigate further?

## Report contents

| View | What it helps investigate |
|---|---|
| Overview | Headline sales, profit, quantity, and order KPIs |
| Sales by region | Regional contribution and comparison |
| Profit trends | Profit patterns presented in the report |
| Customer type | Sales mix across customer categories |

## Screenshots

### Overview
![Sales dashboard overview](https://github.com/user-attachments/assets/41a93e4f-b777-41e0-bea0-d0d341b49a53)

### Sales by region
![Sales by region](https://github.com/user-attachments/assets/d93b4fce-ab43-40dd-ab9a-2f4f28dc5637)

### Profit trends
![Profit trends](https://github.com/user-attachments/assets/5f497a09-db56-465e-b824-5993ef3d3339)

### Customer type
![Customer type breakdown](https://github.com/user-attachments/assets/cac7a484-bb08-4bc5-8f58-71f728fec6b2)

## Tools and skills demonstrated

- **Power BI Desktop** — report authoring, KPI cards, charts, filters, and slicers
- **Power Query** — data preparation within the Power BI workflow
- **DAX** — business measures for sales, profit, quantity, and order count
- **MySQL** — database technology used in the project

## Reproducibility and scope

- The Power BI PBIX report is included in this repository.
- The source dataset, MySQL schema, and database setup scripts are not currently included.
- Dataset provenance, licensing, refresh instructions, and exact measure definitions should be added before describing the report as fully reproducible.
- Screenshots illustrate the report interface; they are not independent validation of the underlying data.

## Suggested next improvements

- Add the source dataset or a small, licensed sample with provenance and usage terms.
- Include MySQL schema and reproducible import/query instructions.
- Document DAX measure definitions and business logic.
- Add a short data dictionary and validation checks for totals and missing values.


### Data documentation

- [Data dictionary](docs/DATA_DICTIONARY.md) — field meanings, grain, required attributes and data-quality notes.
- [KPI definitions](docs/KPI_DEFINITIONS.md) — calculation logic, aggregation grain and interpretation boundaries.

## Business analysis documents

- [Business Requirements Document (BRD)](docs/BRD.md) — stakeholders, scope, business requirements and acceptance approach.
- [Requirements Traceability Matrix (RTM)](docs/RTM.md) — requirement-to-report evidence mapping, UAT scenarios and reproducibility gaps.
- [UAT test cases](docs/UAT_TEST_CASES.md) — test IDs, preconditions, steps, expected results and execution status.

## Agile delivery and user stories

See the [Jira-style Agile delivery plan](docs/AGILE_DELIVERY_PLAN.md) for the product goal, personas, prioritized epics, user stories, acceptance criteria, proposed sprint sequence and Definition of Done. This is portfolio planning documentation, not a claim of historical Jira usage or completed Scrum ceremonies.

## Data, licensing, and third-party assets

This repository does not claim ownership of third-party datasets, source documents, trademarks, images, fonts, or other external materials. Any such material remains subject to its original owner's license and usage terms. The dashboard and documentation are portfolio work; their publication does not grant permission to redistribute underlying source data or third-party assets. Where source-data provenance or permissions are not documented in this repository, treat them as unverified and do not assume unrestricted reuse.
