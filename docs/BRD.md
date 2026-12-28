# Business Requirements Document (BRD) — Sales Performance Dashboard

## 1. Purpose
Define the business needs for a Power BI sales-performance report intended to help sales stakeholders review headline KPIs and compare regional and customer-segment performance. The current repository is a portfolio demonstration, not an independently reproducible business reporting solution.

## 2. Business problem
Sales managers need a concise, consistent view of sales, profit, quantity and order activity. They also need drill-downs that help identify differences across regions and customer types without confusing revenue with profit or treating descriptive patterns as causes.

## 3. Objectives
- Present headline sales and profitability measures.
- Compare regional sales and profit performance.
- Explain customer-type contribution to sales.
- Support filtering and exploration with clear labels.
- Document KPI definitions and source-data limitations.

## 4. Stakeholders and users
| Stakeholder | Need |
|---|---|
| Sales manager | Headline KPIs and business overview |
| Regional manager | Comparable regional performance |
| Business analyst | Consistent definitions and reconciliation |
| Report consumer | Clear filters, units and labels |
| Portfolio reviewer | PBIX and evidence with honest reproducibility notes |

## 5. Scope
**In scope:** Power BI report, overview KPIs, regional comparison, profit trends, customer-type breakdown, report filters/slicers and supporting documentation.

**Out of scope until source materials are supplied:** independently validated business results, scheduled refresh, governed production semantic model, row-level security, certified data source, and fully reproducible database-to-report deployment.

## 6. Business requirements
| ID | Requirement | Priority |
|---|---|---|
| SPD-BR-01 | Define sales, profit, quantity and order-count KPIs. | Must |
| SPD-BR-02 | Prepare and type source fields consistently. | Must |
| SPD-BR-03 | Validate missing values, duplicates and KPI reconciliation. | Must |
| SPD-BR-04 | Present headline KPI cards with clear units and filter behavior. | Must |
| SPD-BR-05 | Compare sales and profit across regions. | Must |
| SPD-BR-06 | Present profit patterns over the available time dimension. | Should |
| SPD-BR-07 | Compare sales contribution by customer type. | Should |
| SPD-BR-08 | Provide usable report navigation, filters and explanatory labels. | Should |
| SPD-BR-09 | Document data provenance, refresh/setup and report limitations. | Must |

## 7. Non-functional requirements
- **Accuracy:** KPI definitions and aggregation rules are documented and reconciled.
- **Usability:** labels, units, titles and filter behavior are consistent.
- **Performance:** report interactions remain responsive for the documented dataset size.
- **Maintainability:** Power Query transformations and DAX measures are understandable.
- **Governance:** source provenance, licensing and refresh ownership are documented before operational use.
- **Transparency:** screenshots and visuals are not treated as proof of underlying data accuracy.

## 8. Assumptions and dependencies
The PBIX and screenshots are available in the repository. The source dataset and MySQL schema/setup are not currently included. Therefore the exact source provenance, data quality and measure definitions require confirmation in Power BI Desktop before the report can be treated as reproducible.

## 9. Success measures
A reviewer can inspect the report pages, understand KPI labels and filters, and trace measures to documented definitions and a validated source. Until source data and measure evidence are supplied, success is limited to report presentation review.

## 10. Acceptance and sign-off
Acceptance requires a business owner to approve KPI definitions, an analyst to reconcile totals against source data, and a report reviewer to verify filter behavior. These approvals are proposed criteria, not completed sign-offs. See the RTM for current evidence and gaps.
