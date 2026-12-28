# Agile Delivery Plan — Sales Performance Dashboard

> **Portfolio simulation:** Jira-style backlog and proposed sprint plan for demonstrating requirements analysis and iterative BI delivery. This is not a record of an actual Jira board or historical Scrum ceremonies.

## Product goal
Provide sales stakeholders with a clear Power BI view of sales, profit, order volume and customer/region performance, with transparent metric definitions and reliable filtering.

## Personas
- **Sales manager:** monitor headline performance and identify areas needing follow-up.
- **Regional manager:** compare regional contribution and performance.
- **Business analyst:** validate definitions, reconcile figures and explain report behavior.

## Jira-style epics and prioritized backlog

| Epic | Story | Priority |
|---|---|---|
| SPD-EPIC-1 Requirements | SPD-101 — As a sales manager, I want agreed KPI definitions so that teams interpret sales performance consistently. | High |
| SPD-EPIC-1 Requirements | SPD-102 — As a business analyst, I want documented business questions so that report pages address decisions rather than decoration. | Medium |
| SPD-EPIC-2 Data preparation | SPD-201 — As an analyst, I want cleaned and typed sales data so that measures use consistent inputs. | High |
| SPD-EPIC-2 Data preparation | SPD-202 — As an analyst, I want validation and reconciliation checks so that data issues are visible. | High |
| SPD-EPIC-3 Executive reporting | SPD-301 — As a sales manager, I want headline sales, profit, quantity and order KPIs so that I can assess overall performance. | High |
| SPD-EPIC-4 Drill-down analysis | SPD-401 — As a regional manager, I want region comparisons so that I can identify performance differences. | High |
| SPD-EPIC-4 Drill-down analysis | SPD-402 — As a sales manager, I want customer-type comparisons so that I can understand sales mix. | Medium |
| SPD-EPIC-5 Usability and release | SPD-501 — As a report user, I want consistent filters and clear labels so that I can explore the report confidently. | Medium |
| SPD-EPIC-5 Usability and release | SPD-502 — As a reviewer, I want the PBIX, screenshots and setup notes so that I can inspect the report. | Medium |

## Example user story and acceptance criteria

### SPD-301 — Executive KPI overview
**Story:** As a sales manager, I want a concise view of sales, profit, quantity and order count so that I can monitor the business at a glance.

**Acceptance criteria**
1. Each KPI has a documented business definition and aggregation rule.
2. KPI cards respond consistently to applicable report filters.
3. Currency, units, date range and number formats are clearly labeled.
4. Totals are reconciled against the prepared source data.
5. Missing or unavailable source data is disclosed rather than replaced with invented values.

### SPD-401 — Regional performance comparison
**Story:** As a regional manager, I want to compare sales and profit by region so that I can identify areas for further investigation.

**Acceptance criteria**
1. All regions in the validated source are represented.
2. Sales and profit are not conflated; each has a clear label and unit.
3. Filters update the comparison without breaking totals.
4. Any ranking uses a documented measure and sort direction.
5. The report avoids implying that correlation proves a cause.

## Proposed sprint sequence

| Sprint | Goal | Candidate scope |
|---|---|---|
| 1 — Requirements and data | Confirm KPIs, source fields and validation | SPD-101, SPD-102, SPD-201, SPD-202 |
| 2 — Executive view | Deliver core KPI overview | SPD-301 |
| 3 — Analysis views | Add regional and customer mix analysis | SPD-401, SPD-402 |
| 4 — Review and handoff | Improve usability and evidence | SPD-501, SPD-502 |

## Definition of Done
Business definitions are documented; calculations and filter behavior are checked; report pages are reviewed; screenshots and PBIX are available; and data-source/reproducibility limitations are stated.

## Current project caveat
The repository includes the PBIX and screenshots, but the source dataset and database setup are not currently included. Do not claim full end-to-end reproducibility until those materials and provenance are supplied.