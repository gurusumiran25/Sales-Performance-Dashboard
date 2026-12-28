# Requirements Traceability Matrix (RTM) — Sales Performance Dashboard

| Requirement | Implementation / evidence | Verification | Status / caveat |
|---|---|---|---|
| SPD-BR-01 KPI definitions | PBIX report and README overview | Inspect DAX measures in Power BI Desktop and document formulas | Partial; exact measure definitions are not yet committed |
| SPD-BR-02 Data preparation | Power Query transformations within PBIX | Inspect applied steps and data types | Present in PBIX; source files are not in repository |
| SPD-BR-03 Data validation/reconciliation | No independent source dataset or validation script located | Reconcile row counts, nulls, duplicates and totals against source | Not evidenced |
| SPD-BR-04 Executive KPI cards | PBIX and overview screenshot in README | Filter interaction and measure spot-check in Power BI Desktop | Visual evidence exists; calculation correctness not independently verified |
| SPD-BR-05 Regional comparison | PBIX and regional screenshot | Check all regions, totals, sorting and filter behavior | Visual evidence exists; source reconciliation pending |
| SPD-BR-06 Profit trends | PBIX and profit-trend screenshot | Verify date grain, aggregation and filter behavior | Visual evidence exists; time-field semantics need confirmation |
| SPD-BR-07 Customer-type breakdown | PBIX and customer-type screenshot | Validate category coverage and sales totals | Visual evidence exists; source reconciliation pending |
| SPD-BR-08 Usability and navigation | PBIX report pages and screenshots | Manual review of navigation, slicers, titles and accessibility | Partial; requires Desktop acceptance review |
| SPD-BR-09 Provenance and reproducibility | README limitation statement | Add licensed source data, schema, import steps and refresh notes | Gap remains; repository is not fully reproducible |

## UAT scenarios
1. Open the PBIX in a supported Power BI Desktop version and confirm all pages load.
2. Record each KPI's DAX definition, format, aggregation and filter context.
3. Select each region and verify sales/profit values update consistently.
4. Test customer-type filters and reconcile displayed totals.
5. Check profit trend date grain and confirm no missing or duplicated periods.
6. Compare report totals with a documented source extract.
7. Confirm titles, currency, units, date range and data-source caveats are visible.

## Open gaps / release gates
- Commit or link a licensed source dataset and provenance statement.
- Add MySQL schema and reproducible import/setup instructions if MySQL is part of the intended workflow.
- Document DAX measures and Power Query steps.
- Add automated or repeatable reconciliation checks.
- Verify visuals and interactions in Power BI Desktop before claiming calculation correctness.

**Status convention:** Visual evidence exists = a screenshot or PBIX page is present; Verified = calculation and source reconciliation completed. These are intentionally different states.
