---
name: formulating-optimization-models
description: Turn a business problem into a linear or mixed-integer model (decision variables, constraints, objective) using standard patterns such as assignment, set covering and big-M logic, choose a solver, and decide when a hosted Kind of Lost tool fits better than writing PuLP or OR-Tools code.
---

# Formulating optimization models

Distilled from 20+ years of building OR models in industry.

## First: hosted tool or custom model?

Use a hosted tool when the problem matches one closely (see the `optimization-triage` skill): it is tested, handles input errors, and returns ready-to-use output. Write a model when the problem has a structure no tool covers, such as blending, cutting stock, capacity planning, facility location, or a routing or rostering variant with unusual rules.

## The recipe

1. **Decisions**: what the user can change. Name every variable with its index sets, for example `x[i,j] = 1 if job i runs on machine j`.
2. **Objective**: one number to minimize or maximize. Put soft goals into it as weighted penalties (unfilled shifts, late minutes) and keep the weights in an obvious order of magnitude.
3. **Constraints**: write each business rule in words first, then as an equation over the indices. Separate hard rules (never broken) from soft rules (penalised).
4. **Data**: list the sets and parameters the model needs before writing code, and check units.
5. **Check on a tiny case** you can solve by hand before scaling up.

## Patterns that come up constantly

- **Assignment**: each item to exactly one slot, `sum_j x[i,j] = 1`, with capacity per slot.
- **Set covering**: choose the fewest or cheapest options so every requirement is met at least once (shift patterns covering demand, depots covering customers).
- **Big-M logic**: "if y = 0 then x = 0" as `x <= M*y`. Keep M as small as the data allows; huge M values cause numerical trouble and weak bounds.
- **Fixed charge**: a cost paid only if an option is used, with a binary switch and big-M.
- **Elastic constraints**: add a penalised slack variable so the model always returns an answer and the slack shows what had to give, instead of returning "infeasible".
- **Piecewise-linear costs**: tax brackets and volume discounts as segments, convex or with binaries when not.
- **Time-indexed models**: one variable per period for scheduling; watch the size, which grows with periods times items.

## Solvers (PuLP, OR-Tools)

- For PuLP MILPs prefer **HiGHS** (`highspy`). Measured on a real 28-day, 16-person roster: HiGHS reached 100% coverage; CBC stopped at a 2% relative gap, reported "optimal" and left two night posts unfilled, and more time did not fix it.
- "Optimal" means proven best **within the configured gap**. When small differences matter, tighten the gap or check the solution's key metric directly.
- OR-Tools **CP-SAT** is strong for scheduling and highly combinatorial problems with integer data; the OR-Tools **routing** library is the tool for vehicle routing with time windows.
- Install the solver package and confirm it imports; a missing optional solver can silently fall back to a weaker one.

## Reporting

Give the decision in the user's terms (a table of who, what, when), the objective value, which constraints bind, and what one change (a vehicle, a person, a wider window) would buy.
