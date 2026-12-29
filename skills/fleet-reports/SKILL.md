---
name: fleet-reports
description: Build fleet reports from DynamicTrack GPS data. Use when the user asks about their vehicles, trucks or fleet - where a vehicle is, mileage, trips, stops, idling, speeding, fuel, refuel, geofence visits, alarms, driving hours or driver behaviour - or wants a fleet report, table, chart or summary for a period.
---

# DynamicTrack fleet reports

Data comes from the DynamicTrack connector (tools `list_vehicles`, `list_groups`, `vehicle_status`, `fleet_settings`, `run_report`, `get_records`, `icop_data`). It is read-only and only covers the signed-in company's vehicles.

## Steps
1. Work out the vehicles and the period. "Yesterday", "last week", "this month" are Malaysia time (UTC+8). If the user names no vehicle, use all vehicles.
2. Call `list_vehicles` once if you need plate numbers or the user gives a partial plate. Match plates loosely ("brn2573" = "BRN 2573"). If the user names a team, depot or group, call `list_groups` and pass `group` instead of listing plates.
3. Pick the report:
   - distance / km / mileage -> `mileage` (per vehicle per day) or `daily-summary`
   - trips, journeys, where it went -> `vehicle-activity`
   - stops, parking, visits -> `stop`
   - idling, engine on not moving -> `idle-analysis`
   - speeding -> `speed`
   - working hours, utilisation -> `vehicle-usage` or `daily-driving-time`
   - geofence in/out, site visits -> `geofence-activity`
   - alarms, events, power cut -> `event-alarm`
   - harsh driving, driver score -> `driver-behavior`
   - fuel, consumption, refuel, fuel theft -> `fuel-sensor-analysis` (only vehicles with a fuel sensor)
   - odometer totals -> `total-odometer`
   - "where is it now", online/offline, ignition -> `vehicle_status`
   - speed limits, which vehicles have a fuel sensor, geofence list and sizes -> `fleet_settings`
   - over-speed by road type -> `dynamic-speeding` / `over-speed`; crashes -> `crash-analysis`; off-route / forbidden stops -> `unauthorized-route` / `unauthorized-stop`; temperature -> `cooling-temperature`; CO2 -> `carbon-footprint`; road tax / insurance / permit due -> `vehicle-trailer-renewal`; driver attendance / working time -> `driver-attendance` / `driver-working-time`
   - drivers, licences, maintenance due, toll, Touch 'n Go, refuel records, fuel card statements, trips/jobs, route plans, warning letters, equipment and trailer registers -> `get_records` with the matching `dataset`
   - ICOP / TMS jobs, checklists, trailers, device dues -> `icop_data` (only for companies that use ICOP; give `month` as YYYY-MM, and a plate / driver name / trailer number when asked about one)
4. `run_report` takes at most 90 days. For longer periods (a year, a half-year), call it once per quarter and combine the results yourself.
5. Results are paged (`page` / `pages` / `total_rows`). When `pages` is more than 1 and the user needs totals or the full list, fetch the remaining pages before answering. Never present page 1 as the whole result.

## Output
- Lead with the answer in one or two sentences (totals, the top vehicles, anything unusual).
- Then a clean table: plate first, then date, then the numbers. Round km to 1 decimal, times as HH:MM, durations as "2h 15m".
- Add a chart when comparing vehicles or days (bar for per-vehicle totals, line for per-day trends).
- Offer a downloadable spreadsheet when the table is long.
- Refer to vehicles by plate only. Never show internal IDs, IMEIs or account numbers.
- If a report says a vehicle has no fuel sensor or no data, say so plainly instead of guessing.
- Times are Malaysia time; say so once if the user might be elsewhere.
