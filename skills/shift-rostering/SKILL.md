---
name: shift-rostering
description: Build 24/7 staff rosters (nurses, guards, plant crews, help desks) with the Shift Scheduler - collecting people, shifts, demand and availability, starting from a built-in example, and explaining coverage, unfilled posts and what "optimal" means for the result.
---

# Shift rostering with the Shift Scheduler

The server solves a mixed-integer model. Hard rules are never broken: availability, skills, minimum rest between shifts, maximum consecutive days and nights, no day shift right after a night, maximum hours. Unfilled posts are allowed but penalised and reported. Limits: 60 people, 42 days, 12 shifts, 12 demand types.

## Start from an example

Call `list_shift_examples`, then `get_shift_example`, and edit that input to the user's situation. It is faster and less error-prone than building the input from scratch.

## Gather

1. **Shifts**: name, start and end time (overnight shifts are fine).
2. **Demands**: how many people of each role or skill each shift needs.
3. **People**: names or a headcount, skills, and limits on hours, days or nights.
4. **Days**: a list of dates or weekdays, or a count; if omitted, the server plans the next 7 days and says so.
5. **Availability**: per-person grids keyed `DAY|SHIFT`, with 0 for unavailable and `f` for must-work.

## Solve

Send one `build_shift_roster` call at a time. If the status is `running`, call `get_shift_roster_result` with the `job_id`. If the status is `too_large`, shorten the horizon or reduce people or shift types.

## Read the result

- Check the **coverage** block before calling a roster complete. An unfilled post usually means too few people with that skill, availability that is too tight, or an hour cap that is too low (a low cap looks exactly like short staffing).
- `optimal` means proven best **within the solver's optimality gap**, not necessarily that every post is covered. `feasible` means a valid roster that may not be the best.
- Report hours and nights per person so the user can check fairness.

## Not supported

Shift-swap marketplaces, payroll, time clocks and staff messaging. Fairness covers only the roster being solved; to account for past months, lower limits for people who worked more last time.
