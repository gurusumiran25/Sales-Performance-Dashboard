# KPI Definitions — Sales Performance Dashboard

## Status

This document records the intended business interpretation of the KPIs described in the repository README. The PBIX's exact DAX measures, source schema and source dataset are not currently available for independent verification. Formulas below are **proposed definitions for stakeholder confirmation**, not claims about the existing report implementation.

## 1. Proposed KPI catalogue

| KPI | Proposed business definition | Candidate calculation | Verification status |
|---|---|---|---|
| Total Sales | Sum of eligible sales value in the selected filter context | SUM of transaction sales amount | Confirm tax, shipping, discounts, returns and currency treatment |
| Total Profit | Sum of profit for eligible transactions | SUM of transaction profit amount | Confirm cost basis and whether adjustments are included |
| Total Quantity | Total units sold | SUM of transaction quantity | Confirm unit of measure and treatment of returns |
| Order Count | Number of distinct eligible orders | DISTINCTCOUNT of order ID | Confirm order ID grain and treatment of cancelled/returned orders |
| Sales by Region | Sales value attributed to each region | Total Sales grouped by region | Confirm region mapping and treatment of missing regions |
| Profit Trend | Profit aggregated over a selected date grain | Total Profit grouped by calendar period | Confirm date field, date table and period grain |
| Sales by Customer Type | Sales value attributed to each customer category | Total Sales grouped by customer type | Confirm category mapping and treatment of unknown values |

## 2. Filter and aggregation rules to confirm

- All KPI cards should respond consistently to intended report slicers and page/report filters.
- Totals should reconcile to the same eligible source population as the corresponding breakdown visuals.
- Order Count should use a documented order-level key, not assume one row equals one order.
- Profit should not be described as margin. If a margin KPI is added, define it separately as profit divided by sales under an approved denominator rule.
- Currency values must not be aggregated across currencies without an approved conversion method.
- Date trends should use a documented calendar and date grain.
- Blank or unmapped region/customer categories should be visible or explicitly excluded with a documented rule.

## 3. Acceptance and reconciliation

Before these definitions are treated as approved:

1. Inspect the PBIX measures and copy the exact DAX expressions into the technical appendix.
2. Obtain the authorized source dataset and MySQL schema/setup.
3. Agree definitions with a business owner.
4. Independently calculate sample totals from source data.
5. Reconcile cards and breakdowns under default and filtered contexts.
6. Record PBIX version, dataset version, Power BI Desktop version, tester, results and evidence.

## 4. Current limitation

The repository's source dataset and database setup are not included, and exact DAX expressions have not been verified. These definitions are a review baseline only; they do not certify the report's numerical accuracy or readiness for operational decision-making.
