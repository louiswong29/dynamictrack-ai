# DynamicTrack for Claude and ChatGPT

Ask Claude about your fleet in plain English, Bahasa Melayu or Chinese, using live data from your DynamicTrack GPS account.

## What you can ask

- "Where is BRN 2573 now?"
- "Mileage for all trucks last week, as a table"
- "Which trucks idled the most this month? Make a chart"
- "Speeding report for yesterday"
- "When did BRN 2573 enter and leave the Eng Lian geofence on 24 Dec?"
- "Which vehicles have been offline for more than a day?"

## How it works

The plugin adds the DynamicTrack connector and two skills that tell Claude which report to use and how to present it. When you connect, you sign in on DynamicTrack's own page with your normal DynamicTrack username and password. Claude never sees your password.

## Connect

- **Claude:** install this plugin, or add a custom connector with the URL `https://dynamictrack.tdtgps.com/api/mcp`.
- **ChatGPT:** add a connector (app) with the same URL `https://dynamictrack.tdtgps.com/api/mcp` and sign in with your DynamicTrack login.

## Your data

Access is read-only. Claude can read your vehicles' positions, trips and reports, but cannot change settings, edit vehicles or send commands to trackers. You only see your own company's vehicles. Each report covers at most 30 days. Data is read from DynamicTrack when you ask and is not stored by the connector.

Access must be enabled for your account by Dynamic Track. Contact your Dynamic Track representative or info@totaldynamictech.com.

## Support

Email info@totaldynamictech.com.

- Privacy Policy: https://dynamictrack.tdtgps.com/privacy.html
- Terms of Use: https://dynamictrack.tdtgps.com/terms.html
