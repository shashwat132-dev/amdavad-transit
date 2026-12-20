# Amdavad Metro + BRTS

**Live site:** https://shashwat132-dev.github.io/amdavad-transit/

Ahmedabad–Gandhinagar public transport in one place. The twin cities have no unified planner: metro, BRTS, city eBus, AMTS and GSRTC each live in separate apps and timetables. This brings them together in a single, fast, phone-friendly page.

## What it does

- **Multimodal journey planner** — Metro (all 4 lines, 54 stations) + Janmarg BRTS (incl. airport routes 15/18 and the 201 circular) + Gandhinagar PM eBus + AMTS (opt-in, labelled unreliable) + GSRTC Pathikashram↔Ahmedabad corridor. Distinct options only: fastest, least walking, fewest changes, cheapest — near-duplicates collapsed.
- **Real operating limits** — GMRC first/last trains enforced station-by-station (Gandhinagar Yellow line ends ~9 pm, GIFT Violet ~7 pm, Ahmedabad lines ~11 pm), Sunday headway stretching, last-train warnings, GSRTC fallback late evening.
- **Live buses** — BRTS, eBus and AMTS GPS positions refreshing every 15 s. Faded = stopped (speed 0), with stopped-duration tracking ("hasn't moved in ~6 min", "moved again after ~3 min"). Tap a route in a plan to jump to its live buses on the map.
- **Place search** — Google Places with OpenStreetMap fallback, current-location nearest stations, paste-a-Maps-link support.
- **Honest data labels** — timetable estimates vs live GPS are always distinguished; known gaps (unpublished eBus routes, airport BRTS GPS) are disclosed in the UI, not hidden.

## Data sources

- Live vehicles & timetables: [reclaim.city open transit data](https://maps.reclaim.city/amts/) (AMTS/BRTS/GGTSL feeds)
- Metro stations & hours: GMRC timetable (effective 18 May 2026), OpenStreetMap coordinates
- Maps: © OpenStreetMap contributors, Leaflet
- Place search: Google Places API (domain-restricted key)

## Reliability

Data quality is audited (live-feed freshness, route coverage, coordinate checks, planner probes) and re-checked weekly. Current audit: `RELIABILITY-AUDIT.md`.

Not affiliated with GMRC, Janmarg, GGTSL, GSRTC or AMC. Metro times/fares are estimates; check station boards for the train you plan to take.

## Licence

MIT
