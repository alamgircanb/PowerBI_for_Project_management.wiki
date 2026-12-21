Notes and guides for the Power BI dashboards in this repo, by **Md Alamgir Hossain**, PMP, CSM, ITIL.

The repo holds the files. This wiki explains how to read the dashboards and why they are built the way they are.

## PMO Portfolio Performance

A provincial agency runs 28 projects in six programs. Spending looks close to budget, so is the portfolio on track?

[![PMO Portfolio Performance dashboard](https://raw.githubusercontent.com/alamgircanb/PowerBI_for_Project_management/main/PMO_Portfolio_Performance/images/page-1-portfolio-performance.png)](https://github.com/alamgircanb/PowerBI_for_Project_management/tree/main/PMO_Portfolio_Performance)

| If you want to | Go to |
| --- | --- |
| Read the dashboard page by page | [Dashboard Guide](Dashboard-Guide) |
| Understand CPI, SPI and EAC | [Earned Value Explained](Earned-Value-Explained) |
| See results by city on a map | [Regional View](Regional-View) |
| See how the tables connect | [Data Model](Data-Model) |
| Follow the cleaning work | [Data Cleaning](Data-Cleaning) |
| Open the report or practise with the data | [Open the Report](Open-the-Report) |

## How it is built

```mermaid
flowchart LR
    A["Messy workbook<br/>14 raw sheets"] --> B["Power Query<br/>clean and reshape"]
    B --> C["Star schema<br/>5 facts, 10 dimensions"]
    C --> D["DAX measures<br/>CPI, SPI, EAC"]
    D --> E["Portfolio<br/>performance"]
    D --> F["Cost<br/>analysis"]
    D --> H["Schedule<br/>and regions"]
```

> **Fictional data.** Every agency, project, person and vendor is invented for practice. Figures are as of 30 November 2026, in Canadian dollars, with an April to March fiscal year.
