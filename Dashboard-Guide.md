The report has three pages. Each one answers a different question.

## 1. PMO Portfolio Performance: are we on track?

![Portfolio performance page](https://raw.githubusercontent.com/alamgircanb/PowerBI_for_Project_management/main/PMO_Portfolio_Performance/images/page-1-portfolio-performance.png)

- **Start with the KPI cards.** CPI 0.93 and SPI 0.91 are both under 1.00, so the portfolio is over cost and behind schedule.
- **Then the program table.** CPI and SPI are coloured red below 0.90, amber from 0.90 to 0.99, and green at 1.00 and above.
- **Use the scatter chart to compare programs.** Bottom left is late and over cost. Top right is healthy. Data and Reporting is the only program with a CPI above 1.00.

## 2. Cost Analysis: why are costs over?

![Cost analysis page](https://raw.githubusercontent.com/alamgircanb/PowerBI_for_Project_management/main/PMO_Portfolio_Performance/images/page-2-cost-analysis.png)

- **The waterfall splits the variance by cost category.** Contractors are the largest overrun at -$685K, followed by construction and materials at -$570K.
- **The matrix shows where it happens.** Contractors in Digital Modernization (-$441K) and construction in Community Infrastructure (-$434K) make up over half of the total overrun.
- **Vendor visuals show spend only.** Budgets are not set by vendor, so there is no vendor variance.

## 3. Schedule and Regions: where and when do delays happen?

![Schedule and regions page](https://raw.githubusercontent.com/alamgircanb/PowerBI_for_Project_management/main/PMO_Portfolio_Performance/images/page-3-schedule-and-regions.png)

- **102 of 142 completed milestones were late**, so 28% were on time.
- **Design has the most late milestones**, so delays start before the build phase.
- **Moose Jaw is furthest behind** with an SPI of 0.72. See the [Regional View](Regional-View).

## Reading it with care

- **Don't use a date slicer with CPI or SPI.** Earned value ignores date filters, while actual cost does not.
- **Check for paused projects.** Facilities Renewal shows an SPI of 0.83. Without the on-hold Warehouse Consolidation project it is 1.00.
- **EAC does not add up across programs.** It is a ratio, so the total uses the portfolio CPI.
