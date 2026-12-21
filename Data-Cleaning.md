The source workbook copies the problems found in real exports. Everything was cleaned in Power Query, with automatic type detection turned off.

## The order that worked

```mermaid
flowchart LR
    A["Remove title rows<br/>and totals"] --> B["Trim and<br/>fix case"]
    B --> C["Replace<br/>placeholders"]
    C --> D["Set types<br/>with locale"]
    D --> E["Remove<br/>duplicates"]
    E --> F["Check counts<br/>and totals"]
```

The exact steps differ by table, but the order matters: changing types too early turns text such as `TBD` into errors.

## The problems most likely to give a wrong number

| Problem | What goes wrong if you miss it |
| --- | --- |
| Total row and Total column in the budget | Budget is overstated |
| Credits written as `(brackets)` | Credits get added instead of subtracted |
| 35 duplicate transactions | Actual cost is too high |
| Five test rows for PRJ-999 | Costs appear for a project that doesn't exist |
| 375 hours instead of 37.5 | Timesheet hours are far too high |
| `EMP010` against `EMP-010` | No error, just a (Blank) row in the visuals |

## Check your work

| Check | Expected |
| --- | --- |
| Total budget | $22,119,980 |
| Total actual | $21,126,140.07 |
| Total hours | 90,092 |
| Completed milestones | 142 |
| Open risks and issues | 12 |

Fixes for every table are in [data cleaning](https://github.com/alamgircanb/PowerBI_for_Project_management/blob/main/PMO_Portfolio_Performance/docs/data-cleaning.md).
