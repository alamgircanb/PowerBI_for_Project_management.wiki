A star schema with 5 fact tables and 10 dimensions, joined by 21 one-to-many relationships. The dotted line is the one inactive relationship.

```mermaid
erDiagram
    DimProgram ||--o{ DimProject : ProgramID
    DimDepartment ||--o{ DimProject : DepartmentID
    DimRegion ||--o{ DimProject : RegionID
    DimProject ||--o{ FactBudget : ProjectID
    DimProject ||--o{ FactActualCost : ProjectID
    DimProject ||--o{ FactTimesheet : ProjectID
    DimProject ||--o{ FactMilestone : ProjectID
    DimProject ||--o{ FactRisk : ProjectID
    DimCostCategory ||--o{ FactBudget : CostCategoryID
    DimCostCategory ||--o{ FactActualCost : CostCategoryID
    DimVendor ||--o{ FactActualCost : VendorID
    DimEmployee ||--o{ FactTimesheet : EmployeeID
    DimEmployee ||--o{ FactRisk : OwnerEmployeeID
    DimPhase ||--o{ FactMilestone : PhaseID
    DimRiskCategory ||--o{ FactRisk : RiskCategoryID
    DimDate ||--o{ FactBudget : Month
    DimDate ||--o{ FactActualCost : "Transaction Date"
    DimDate ||--o{ FactTimesheet : WeekEnding
    DimDate ||--o{ FactRisk : "Opened Date"
    DimDate ||--o{ FactMilestone : "Planned Date"
    DimDate ||..o{ FactMilestone : "Actual Date (inactive)"
```

## Fact tables

| Table | One row is | Rows |
| --- | --- | --- |
| FactBudget | A project, cost category and month | 1,922 |
| FactActualCost | A transaction | 2,128 |
| FactTimesheet | An employee, project and week | 10,976 |
| FactMilestone | A project phase | 168 |
| FactRisk | A risk or issue | 154 |

## Why it is built this way

- **Facts never join to each other.** Budget and actual cost have different grains, so they meet through shared dimensions.
- **Two dates on milestones.** Planned Date is active. Actual Date is inactive and available through `USERELATIONSHIP`.
- **A "No Vendor" row** holds internal labour, so it doesn't show up as a blank.
- **Blank dates are kept.** An empty Actual Date means the milestone isn't finished, and the measures rely on that.

Column lists and the full relationship table are in [data model](https://github.com/alamgircanb/PowerBI_for_Project_management/blob/main/PMO_Portfolio_Performance/docs/data-model.md).
