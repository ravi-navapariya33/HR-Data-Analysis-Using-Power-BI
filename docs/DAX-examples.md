# Suggested DAX measures
These are proposed measures, not an extraction of the existing PBIX model. Replace table and column names with those in the imported model and verify termination coding before use.

- Employee count: `DISTINCTCOUNT(HR[EmpID])`
- Terminated employees: `CALCULATE([Employee count], HR[Termd] = 1)`
- Terminated share: `DIVIDE([Terminated employees], [Employee count])`

A snapshot terminated share is not necessarily a period attrition rate. A period rate requires a defined reporting interval and average headcount. Validate totals against the source CSV.
