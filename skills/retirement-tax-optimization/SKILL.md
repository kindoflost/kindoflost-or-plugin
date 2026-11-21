---
name: retirement-tax-optimization
description: Plan Roth conversions or the Roth vs traditional split of retirement savings with linear-programming optimizers over US federal tax brackets - choosing the right tool for working versus retired users, gathering inputs, and presenting results in today's dollars without giving tax advice.
---

# Retirement tax optimization (US)

Two servers, one per life stage.

| User | Tool | Answers |
|---|---|---|
| Still working | Roth vs Traditional Optimizer: `optimize_retirement_contributions` | This year's dollars per account (401(k), Roth 401(k), IRA or backdoor Roth, HSA, brokerage), including employer match, compared with always-traditional and always-Roth. With `find_earliest_retire_age: true` it answers "when can I stop working?" |
| Retired or about to be | Roth Conversion Calculator: `optimize_roth_conversions` | How much to convert to Roth each year, which account funds spending, the tax paid, and after-tax wealth with vs without conversions |

## Gather

- Working: age, salary, retirement age, spending in retirement, balances, plan features. Call `get_contribution_example` for the shape.
- Retired: age, balances (traditional, Roth, brokerage), yearly spending, Social Security amount and start age. Call `get_conversion_example` for the shape (`single` or `married`).

## Present the result

- All money is in **today's dollars**; the return is a real, after-inflation return.
- Give the year-by-year conversion amounts (or this year's contribution split), the tax, the ending balances, and the difference against the comparison plans.
- Repeat the assumptions the server reports (return, future tax rate, state). A different assumption can change the answer.
- Advanced options on the conversion tool are off by default: IRMAA (Medicare surcharges), the 3.8% NIIT and real state brackets by state code. Mention them when they could matter.

## Limits

One household, US federal tax. Conversion tool: optional real state brackets; no pensions with survivor options, no ACA subsidy modeling. Contribution tool: one or two earners, optional flat state rate; no pensions, rental or business income. Results are optimal for the stated assumptions under current law only: **not tax advice**. Suggest a tax professional before large conversions.
