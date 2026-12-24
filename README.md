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
![P&L matrix](images/pl-statement.png)

### Executive dashboard
![Executive dashboard](images/executive-dashboard.png)

### Expense drivers
Expenses by cost centre category, filterable by FY2024 and FY2025.

![Expense drivers](images/expense-drivers.png)

## Findings
- _Revenue change, 2024 to 2025: add figure_
- _Profit change, 2024 to 2025: add figure_
- _Main driver of margin pressure: add the expense line and how much it grew_

## Recommendations
1. _Add recommendation_
2. _Add recommendation_
3. _Add recommendation_

## Repository structure
```
finsight-financial-analytics/
├── README.md
├── FinSight.pbix
└── images/
```

## Author
Udoh Jennifer Gertrude
