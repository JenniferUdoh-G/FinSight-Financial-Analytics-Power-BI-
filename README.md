# FinSight-Financial-Analytics-Power-BI-

Profit and loss analysis for FinSight Distribution & Consumer Products Ltd., a Nigerian FMCG distributor case study.

## Business question
Revenue grew from 2024 to 2025, but profit did not. Why?

## Tools
Power BI Desktop, Power Query, DAX

## Data preparation
- Cleaned all five source tables in Power Query.
- Kept the two Lagos branches as separate records (8 branches in total).
- Labelled 58 rows with a null CostCentreID as `CC999 – Unassigned` and added it to the cost centre dimension.

## Data model
Star schema:
- **Fact:** FactFinancialTransactions
- **Dimensions:** DimAccount, DimDepartment, DimBranch, DimCostCentre, Date table (created with DAX)

![Data model](images/data-model.png)

## Key measures
- P&L signs are handled with a `NaturalSignMultiplier` (Revenue +1, Cost of Sales -1), verified with a check measure that returns 0.
- The P&L matrix uses a `PL Layout` table with a `PL Value` measure.
- Year-on-year and month-on-month comparisons.

## Report

### P&L statement
![P&L matrix](im<img width="960" height="531" alt="Data model image" src="https://github.com/user-attachments/assets/61862d8c-1e7a-4e5a-80a4-fb0e3ce84cd1" />
ages/pl-statement.png)

### Executive dashboard
![Executive dashboard](images/executive-dashboard.png)

### Cost efficiency
Cost efficiency by branch and department for FY2024 and FY2025.

![Expense drivers](images/expense-drivers.png)

## Findings
Revenue grew, but the net loss almost doubled.

| Line (₦ million) | FY2024 | FY2025 | Change |
|---|---|---|---|
| Revenue | 1,410.1 | 2,152.2 | +52.6% |
| Cost of sales | 1,174.1 | 1,901.1 | +61.9% |
| Gross profit | 236.0 | 251.1 | +6.4% |
| Operating expenses | 888.7 | 1,581.9 | +78.0% |
| Net loss | 691.1 | 1,375.4 | +99.0% |

1. **Gross margin fell from 16.7% to 11.7%.** Cost of sales grew faster than revenue, so ₦742m of extra revenue added only ₦15m of gross profit.
2. **Operating expenses drove most of the decline.** They rose by ₦693m and went from 63.0% to 73.5% of revenue.
3. **Every branch made a loss over the two years.** Benin (-95% net margin) and Kano (-91%) had the weakest margins. Lagos Mainland had the largest loss, about ₦511m.
4. **Supply Chain & Operations carried the most cost:** about ₦2.93bn, or 52% of total expenses across both years.

## Recommendations
1. **Restore gross margin.** Review selling prices, discounts and supplier terms, and set a minimum gross margin for each sale or product line.
2. **Control operating expenses.** Break down the ₦693m increase by account and cost centre, then set budgets with monthly variance reviews, starting with Supply Chain & Operations.
3. **Review branch performance.** Prioritise Lagos Mainland for the size of its loss, and Benin and Kano for their margins. Give each branch a turnaround target and review it quarterly.

## Repository structure
```
finsight-financial-analytics/
├── README.md
├── FinSight.pbix
└── images/
```

## Author
Udoh Jennifer Gertrude
