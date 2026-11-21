# Kind of Lost Optimization Tools

Operations research for everyday problems, inside Claude. This plugin connects six free, hosted optimization engines and adds five skills that help Claude recognize an optimization problem, pick the right engine, collect the right data and explain the answer.

The engines are real solvers (Google OR-Tools, mixed-integer and linear programming), not heuristics dressed up as answers. No sign-up and no API key.

## What's included

### MCP servers (remote, HTTPS, no authentication)

| Server | Endpoint | What it does | Web version |
|---|---|---|---|
| Fleet Route Optimizer | `https://routing.kindoflost.com/mcp` | Routes for one or more vehicles from one depot: stop order, arrival times, loads, time windows, capacities, driver phone links | https://routing.kindoflost.com |
| Shift Scheduler | `https://staff-scheduling.kindoflost.com/mcp` | 24/7 staff rosters with hard rest, skill and availability rules | https://staff-scheduling.kindoflost.com/shift-schedule |
| Balanced Group Maker | `https://group-maker.kindoflost.com/mcp` | Splits people into balanced groups or teams, with together/apart rules | https://group-maker.kindoflost.com |
| Roth Conversion Calculator | `https://roth-conversion-calculator.kindoflost.com/mcp` | Year-by-year Roth conversion plan over US federal brackets | https://roth-conversion-calculator.kindoflost.com |
| Roth vs Traditional Optimizer | `https://roth-vs-traditional-calculator.kindoflost.com/mcp` | Best split of yearly retirement saving across Roth and traditional accounts | https://roth-vs-traditional-calculator.kindoflost.com |
| DFS Lineup Optimizer | `https://nhl-lineup-optimizer.kindoflost.com/mcp` | Daily fantasy lineups for MLB, NFL, NHL and NBA under salary caps and your rules | https://nhl-lineup-optimizer.kindoflost.com |

### Skills

- **optimization-triage**: spots optimization problems, maps them to the right server, lists the data to collect and what is out of scope.
- **route-planning**: depots, stops, vehicles, time windows, non-US addresses, unfound addresses, dropped stops and driver links.
- **shift-rostering**: people, shifts, demand and availability; reading coverage and what "optimal" means.
- **retirement-tax-optimization**: which Roth tool to use, the inputs, and how to present results in today's dollars (not tax advice).
- **formulating-optimization-models**: how to turn a business problem into a linear or integer model, common patterns, and solver choice.

## Data that leaves the plugin

The plugin contains no code that runs on your machine. It only declares the six remote servers above. When Claude calls one, the data in that call is sent to that server:

- Fleet Route Optimizer: depot and stop addresses or coordinates, stop ids, demands, time windows, vehicle settings. Addresses are geocoded through US Census and OpenStreetMap services, and successful lookups are cached on the server.
- Shift Scheduler: shift definitions, demand, and people as names or labels with skills, limits and availability.
- Balanced Group Maker: the list of people and the fields to balance.
- Roth tools: ages, salary, balances, spending, Social Security and plan settings. No names or account numbers are needed.
- DFS Lineup Optimizer: the player pool (salary file rows), projections and lineup rules.

Each server logs anonymized usage (counts and masked fields, no IP addresses) to measure whether the tools work. Use labels instead of real names where possible. Privacy policies:

- https://routing.kindoflost.com/privacy
- https://staff-scheduling.kindoflost.com/privacy
- https://group-maker.kindoflost.com/privacy
- https://roth-conversion-calculator.kindoflost.com/privacy
- https://roth-vs-traditional-calculator.kindoflost.com/privacy
- https://nhl-lineup-optimizer.kindoflost.com/privacy

## Limits

The servers are free and solve one problem at a time, so send one request at a time. Routing: 100 stops, 50 address lookups and 25 vehicles per call. Rostering: 60 people, 42 days. Group maker: 300 people. Results are optimal for the stated inputs and assumptions only. The Roth tools are not tax advice and DFS results are for entertainment.

## Support

mario@kindoflost.com
