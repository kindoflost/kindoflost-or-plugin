---
name: route-planning
description: Plan delivery or service routes with the Fleet Route Optimizer - gathering depot, stops, vehicles and time windows, handling addresses outside the US and addresses that cannot be found, and explaining the routes, dropped stops and driver links that come back.
---

# Route planning with the Fleet Route Optimizer

The server uses Google OR-Tools (guided local search over real road driving times). It returns the best routes found in the time allowed, not a proof of optimality. Limits: 100 stops, 50 addresses to look up, 25 vehicles per call; one depot, deliveries only, one trip per vehicle.

## Gather

1. **Depot**: where every vehicle starts and ends, as `{"address": ...}` or `{"lat": ..., "lon": ...}`, with opening and closing times if they matter. If no depot is given, the first stop becomes the depot and the server says so.
2. **Stops**: an id, an address or lat/lon, and optionally demand, service minutes and a time window.
3. **Vehicles**: a count, or one object per vehicle with capacity, max route minutes and fixed cost (raise fixed cost to use fewer vehicles).

Call `get_route_example` to see the exact shape, or `check_request` first if unsure the problem fits.

## Addresses

- Lat/lon skips the lookup entirely and is the most reliable input.
- Addresses outside the US: set `country` to `OTHER` and write each address with its city and country.
- Lookups that time out are cached on the server; calling again with the same input continues where it stopped. The result says which addresses were not looked up.
- Addresses that cannot be found: by default the call fails and names them. With `skip_unfound_addresses: true` the server routes every other stop and lists the left-out ones in `assumptions`, so the user can fix them later. The depot is never skipped.

## Solve

- Put every vehicle in **one** `optimize_routes` call, not one call per driver.
- Send calls one at a time. If the status is `running`, call `get_route_result` with the `job_id`.

## Explain the result

- For each route: the stop order, arrival times, load carried and route minutes.
- Unserved (dropped) stops mean the time windows, capacities or route limits could not all be met. The result's hint says which rule binds; suggest widening that window, adding a vehicle or raising the limit.
- Each route has a `driver_link`: a phone page with tap-to-navigate for every stop, with nothing stored. Give each driver their own link.
- Re-optimizing during the day: pass the current routes as `previous_routes`; the solver starts from them and fits new stops in.
