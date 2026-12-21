Budget minus actual shows how much money is left. It does not show how much work that money bought. Earned value does.

## The three inputs

| Term | Question it answers | Portfolio value |
| --- | --- | --- |
| Planned value (PV) | How much work should be done by now? | $21,612,930 |
| Earned value (EV) | How much work is done? | $19,577,161 |
| Actual cost (AC) | What did it cost? | $21,126,140 |

## The results

| Measure | Formula | Result | Meaning |
| --- | --- | --- | --- |
| CPI | EV / AC | 0.93 | Each dollar spent delivered 93 cents of planned work |
| SPI | EV / PV | 0.91 | Work is behind the plan |
| Cost variance | EV - AC | -$1,548,979 | The work done cost more than planned |
| Schedule variance | EV - PV | -$2,035,769 | Less work is done than planned |
| EAC | Budget / CPI | $23,870,151 | Expected final cost if this rate continues |

## Why the simple view misleads

The budget is $22.12M and $21.13M is spent, so about $1M is left. But $2.5M of planned work is still to do. The portfolio looks under budget only because work is unfinished.

## How this report measures earned value

A phase earns its share of the project budget only when its milestone is complete.

| Phase | Weight |
| --- | --- |
| Initiation | 10% |
| Planning | 10% |
| Design | 20% |
| Build | 35% |
| Testing | 15% |
| Closeout | 10% |

**Example:** a $100,000 project has finished Initiation, Planning and Design. It has earned 10% + 10% + 20% = 40%, or $40,000. If Build is half done, it earns nothing for that yet.

This keeps the numbers objective, but slightly conservative. The DAX is in [DAX measures](https://github.com/alamgircanb/PowerBI_for_Project_management/blob/main/PMO_Portfolio_Performance/docs/dax-measures.md).
