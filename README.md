# FinSight Financial Performance Analysis (FY2024 vs FY2025)

A Power BI analysis answering one question from the managing director: **sales rose in 2025, so why didn't profit?**

Completed for the DSA Data Analytics Class Cohort 2.0. Figures are in naira (₦ million) unless stated.

![Executive dashboard](images/01-executive-dashboard.png)

## Key findings

| Measure | FY2024 | FY2025 | Change |
|---|---|---|---|
| Revenue | 1,410.09 | 2,152.18 | +52.6% |
| Total costs (cost of sales + operating expenses) | 2,062.77 | 3,482.98 | +68.8% |
| Gross margin | 16.73% | 11.67% | -5.06 points |
| Profit / (loss) before tax | (691.10) | (1,375.38) | Loss up 99.0% |

- Costs grew faster than revenue, so the loss before tax roughly doubled to ₦1.38bn.
- Four cost lines drove about 59% of the cost increase (₦836.87m of ₦1,420.21m): diesel and fuel, importation and customs clearance, inbound freight, and outbound freight.
- Diesel and fuel rose 183%, from ₦176.88m to ₦500.97m, and went from 12.5% to 23.3% of revenue.
- All 8 branches lost money in 2024, and 7 lost more in 2025. Abuja Central was the only branch where the loss fell.

## Recommendations

1. **Diesel and fuel:** have Facilities and Administration own the investigation, track fuel and generator use, and assess alternatives such as solar once costs are known.
2. **Importation and customs:** have Supply Chain and Operations check tariffs, shipment volumes, clearance delays and exchange rates.
3. **Freight:** have Logistics and Fleet review the transport arrangements behind inbound and outbound freight.
4. **Branches:** have Finance review operating expenses in all 8 branches and set up monthly expense tracking instead of waiting for year end.

## Data

The FinSight Financial Analytics workbook provided for the project, covering 1 January 2024 to 31 December 2025.

| Table | Rows | Role |
|---|---|---|
| FactFinancialTransactions | 4,500 | Every transaction: date, amount and codes |
| DimAccount | 38 | Account names, types and P&L sections |
| DimDepartment | 10 | Department names |
| DimBranch | 8 | Branch names and locations |
| DimCostCentre | 12 | Cost centre names and categories |
| Date table | 731 days | Built in Power BI for year and month comparisons |

**Data notes**
- 96 transactions have no department and 58 have no cost centre. They are included in all totals and appear as (Blank) in the department and cost centre tables, so those tables cannot show who owns about ₦115.7m of department costs and ₦76.8m of cost centre costs.
- The data does not include the price of solar, so its effect against diesel could not be assessed.

## Method

1. Loaded the fact and dimension tables into Power BI and related them in a star schema.
2. Built a date table to compare 2024 against 2025 by year and month.
3. Defined Total Costs as Cost of Sales plus Operating Expenses, with Other Income and Other Expenses shown below operating profit.
4. Built a six-page report: executive dashboard, monthly trends, profit and loss, branch analysis, cost drivers, and departments and cost centres.
5. Checked every figure in the report against the dashboard and the profit and loss statement.

**Tools:** Power BI.

## Dashboard pages

| | |
|---|---|
| ![Monthly trends](images/02-monthly-trends.png) | ![Profit and loss](images/03-profit-and-loss.png) |
| ![Branch analysis](images/04-branch-analysis.png) | ![Cost driver analysis](images/05-cost-driver-analysis.png) |
| ![Departments and cost centres](images/06-department-and-cost-centre.png) | |

## Files

- `FinSight_Financial_Analysis_Report.pdf`: the full written report
- `images/`: screenshots of each dashboard page
- `FinSight.pbix`: the Power BI file (download it and open in Power BI Desktop)

## Author

Bolanle Nafisat Bolarinwa | [LinkedIn](https://linkedin.com/in/bolanle-bolarinwa) | [GitHub](https://github.com/nafeysah)
