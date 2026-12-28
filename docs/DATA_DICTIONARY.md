# Data Dictionary — Sales Performance Dashboard

## Status and evidence boundary

The repository contains `SalesPerformance_Dashboard.pbix` and report screenshots, but does not currently contain the source dataset, MySQL schema, or database setup scripts. The PBIX model and its exact column names have not been independently inspected in this documentation pass.

Accordingly, this is a **business-facing field catalogue**, not a verified physical-schema dictionary. Field names below are conceptual labels derived from the report's documented business questions. Replace them with exact source/model names after inspecting Power Query and the model in Power BI Desktop.

## 1. Report subject areas

| Subject area | Conceptual fields | Expected business meaning | Verification status |
|---|---|---|---|
| Sales transaction | Order ID | Identifier used to distinguish orders | Exact field and uniqueness rule unverified |
| Sales transaction | Order date | Date used for time-based analysis | Exact field and date grain unverified |
| Sales transaction | Sales amount | Monetary value used in total sales | Currency, tax, discount and aggregation rules unverified |
| Sales transaction | Profit amount | Profit value used in profitability analysis | Cost and margin calculation unverified |
| Sales transaction | Quantity | Units sold | Unit definition and aggregation unverified |
| Sales transaction | Region | Geographic sales grouping | Source categories and mapping unverified |
| Customer | Customer type | Customer segment used in sales mix analysis | Exact categories and null handling unverified |

## 2. Report-level measures described in README

| Displayed KPI / analysis | Business meaning | Physical implementation status |
|---|---|---|
| Total sales | Aggregate sales amount for the current filter context | Exact DAX expression not verified |
| Total profit | Aggregate profit amount for the current filter context | Exact DAX expression not verified |
| Total quantity | Aggregate units sold for the current filter context | Exact DAX expression not verified |
| Order count | Number of orders represented in the current filter context | Distinct-count versus row-count rule not verified |
| Sales by region | Sales amount grouped by region | Source mapping and DAX not verified |
| Profit trends | Profit over the report's time dimension | Date grain and measure not verified |
| Sales by customer type | Sales amount grouped by customer type | Category mapping and DAX not verified |

## 3. Required validation before production use

1. Inspect Power Query source steps and record the exact source table and column names.
2. Record data types, primary/business keys, nullability and valid category values.
3. Confirm whether order count is a distinct order count or a transaction-row count.
4. Confirm whether sales includes tax, shipping, discounts, returns or cancellations.
5. Confirm the profit definition and whether negative profit is retained.
6. Confirm currency and exchange-rate treatment.
7. Reconcile each KPI against an authorized source extract.
8. Document refresh ownership, source licensing and the MySQL schema/import process.

**Do not use the conceptual labels in this document as evidence that those exact columns exist.** Update this dictionary only after the PBIX model and authorized source are inspected.
