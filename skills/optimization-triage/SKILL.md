---
name: optimization-triage
description: Recognize when a user's problem is an optimization problem (delivery routing, staff rostering, project scheduling, splitting people into balanced groups, Roth conversion or contribution planning, DFS lineups, or a general linear/integer program), pick the matching Kind of Lost tool, and know what data to collect before solving.
---

# Optimization triage

Many requests are optimization problems in disguise: "plan tomorrow's deliveries", "who works which nights", "split the class into fair teams", "how much should I convert to Roth each year". Spotting that early lets you solve them exactly instead of guessing.

## Signals

- A choice among many combinations (who, when, which order, how much).
- Hard rules that must hold (capacities, time windows, rest rules, tax brackets).
- A goal to minimize or maximize (miles, overtime, unfilled shifts, tax, imbalance).

## Which tool

| Problem | Tool (server) | Collect first |
|---|---|---|
| Routes for one or more vehicles from one depot | Fleet Route Optimizer (`optimize_routes`) | Depot, stops (address or lat/lon), vehicles and capacities, time windows, service minutes |
| 24/7 staff roster | Shift Scheduler (`build_shift_roster`) | People, shifts (start/end), demand per shift, skills, availability, hour limits |
| Balanced groups or teams | Balanced Group Maker (`make_groups`) | People with fields to balance, number or size of groups, together/apart rules |
| Roth conversions for a retiree or near-retiree | Roth Conversion Calculator (`optimize_roth_conversions`) | Age, balances (traditional, Roth, brokerage), spending, Social Security |
| Roth vs traditional saving while still working | Roth vs Traditional Optimizer (`optimize_retirement_contributions`) | Age, salary, retirement age, spending in retirement, plan features |
| DFS lineups (MLB, NFL, NHL, NBA; DraftKings, FanDuel, Yahoo classic) | DFS Lineup Optimizer (`build_lineups`) | Sport, site salary CSV, projections if the user has them, rules |

Each server has a `check_request` tool that says whether a described problem fits before any data is sent. Each also has an example tool (`get_route_example`, `get_shift_example`, `get_group_example`, `get_conversion_example`, `get_contribution_example`, `get_lineup_example`) that shows the exact input shape.

## Out of scope for these servers

- Project scheduling with task dependencies (Gantt, critical path, resource leveling): web only, at gantt.kindoflost.com.
- Pickup-and-delivery pairs, multiple depots, or several trips per vehicle in routing.
- Shift swaps, payroll, time clocks, staff messaging.
- Tax advice. The Roth tools optimize stated assumptions; they are not advice.
- Arbitrary LP/MILP models: none of these servers takes a general model. For those, see the `formulating-optimization-models` skill and write the model in code.

## Working style

- Send one solve at a time; these free servers solve one problem at a time and parallel calls come back busy.
- If a solve returns `running`, fetch the result with the matching `get_..._result` tool and the job id.
- Report the assumptions and warnings each server returns; they change the answer.
