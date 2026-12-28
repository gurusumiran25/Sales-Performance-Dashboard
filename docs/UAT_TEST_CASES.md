# UAT Test Cases — Sales Performance Dashboard

## Purpose and execution rules
These cases define a proposed manual acceptance pass for the Power BI report. They are not evidence that UAT has been executed. All cases begin as Not run. Record PBIX version, commit SHA, tester, observed result and evidence link when executed.

## Test environment
- Windows with a compatible Power BI Desktop installation.
- Repository PBIX file: SalesPerformance_Dashboard.pbix.
- Source dataset and database setup are not currently included. Obtain the authorized source separately before validating data accuracy.

## Test cases

| ID | Priority / area | Preconditions | Steps | Expected result | Status |
|---|---|---|---|---|---|
| SPD-UAT-001 | Must — PBIX open | Power BI Desktop installed; PBIX available | Open the PBIX and inspect all report pages. | File opens without unrecoverable errors and pages are accessible. | Not run |
| SPD-UAT-002 | Must — KPI labels | Report loaded | Inspect sales, profit, quantity and order-count cards. | Each KPI has a clear title, unit/format and understandable aggregation. | Not run |
| SPD-UAT-003 | Must — KPI calculations | Authorized source extract and measure definitions available | Inspect DAX measures and independently recompute sample totals. | Results reconcile to source calculations within documented rounding rules. | Not run |
| SPD-UAT-004 | Must — Regional comparison | Report loaded; source reconciliation available | Compare sales and profit by region and inspect totals. | Regional values and totals reconcile; sorting and labels are clear. | Not run |
| SPD-UAT-005 | Should — Profit trend | Valid date field and source data available | Inspect date grain and select multiple date ranges. | Trend uses intended date grain and responds correctly to filters. | Not run |
| SPD-UAT-006 | Should — Customer type | Customer categories present | Compare customer-type sales and reconcile category totals. | Categories are complete and totals reconcile to the applicable sales measure. | Not run |
| SPD-UAT-007 | Must — Slicers | Report loaded | Change each slicer and observe affected visuals. | Visuals respond consistently without misleading blanks or unintended filtering. | Not run |
| SPD-UAT-008 | Should — Navigation | Report loaded | Navigate between report pages. | Navigation is predictable and page context remains clear. | Not run |
| SPD-UAT-009 | Should — Formatting | Report loaded | Review currency, decimals, negative values, dates and axis labels. | Units and formats are consistent and readable. | Not run |
| SPD-UAT-010 | Must — Source refresh | Authorized source connection and refresh steps available | Refresh the model and inspect outcome and row counts. | Refresh succeeds and source coverage matches documented expectations. | Not run |
| SPD-UAT-011 | Must — Reproducibility | Source files, schema and setup guide available | Follow setup steps from a clean environment. | Another reviewer can reproduce source connection and transformations. | Blocked — source files/setup are not in repository |
| SPD-UAT-012 | Must — Documentation | README, BRD and RTM available | Compare requirements, KPI descriptions and report contents. | Documentation accurately describes report and discloses unverified provenance. | Not run |

## Test execution record
For each case, record tester, date, PBIX version/commit SHA, Power BI Desktop version, actual result, evidence link, defect ID and retest outcome.

| Role | Name | Decision | Date | Evidence |
|---|---|---|---|---|
| Sales stakeholder | To be assigned | Pending | — | — |
| BI reviewer | To be assigned | Pending | — | — |

## Exit criteria
- All Must cases executed or explicitly blocked with an owner and resolution plan.
- KPI calculations reconciled to an authorized source.
- No open critical/high-severity report defects.
- Source provenance, licensing, refresh and ownership documented.
- Stakeholders approve the report for its intended use.

**Sign-off is pending.** Screenshots and the PBIX alone do not prove KPI accuracy or business acceptance.
