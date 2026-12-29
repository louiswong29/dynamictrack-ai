---
name: fleet-health-check
description: Daily or weekly fleet health check with DynamicTrack. Use when the user asks which vehicles are offline, not reporting, silent, unused, parked too long, or wants a morning fleet overview.
---

# Fleet health check

1. Call `vehicle_status` for all vehicles.
2. Group them:
   - **Offline**: `offline` is true, or `last_update` older than 24 hours. Sort by oldest first and show how long since the last update.
   - **Moving now**: ignition on and speed above 5 km/h.
   - **Idling now**: ignition on and speed 0.
   - **Parked**: ignition off and recent update.
3. Reply with the counts first ("42 vehicles: 30 parked, 8 moving, 1 idling, 3 offline"), then a table of the offline vehicles with their last address and time.
4. For offline vehicles, suggest the usual checks: tracker power or wiring, SIM credit, or the vehicle simply not in use.
5. If the user wants a weekly view, add `daily-summary` for the last 7 days and point out vehicles with zero km.
