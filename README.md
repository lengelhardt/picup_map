# PICUP Across the Map

An interactive, animated map of where the Partnership for Integration of Computation into Undergraduate Physics (PICUP) has gathered, from 2016 to now: workshops, regional DICE events and conference sessions across the United States, alongside the online webinars and virtual workshops.

**View it in your browser:** https://lengelhardt.github.io/picup_map/

Nothing to install. To view it offline, download `index.html` and open it in any modern browser. An internet connection is needed for the map libraries (d3 and topojson) and the web fonts.

## What it shows

- **Map:** one marker per host city, appearing as the timeline reaches its first event. A badge counts repeat visits, and dashed rings mark upcoming events. Nearby cities are nudged apart and joined to their true location by a thin line.
- **Event types:** each DICE (regional workshop) adds a pair of dice beside its city and each SLICE (weeklong summer institute) adds a sword, so repeat events stack up. Small tags mark the 2016–2019 summer Faculty Development Workshops (FDW), departmental workshops (DEPT) and other regional workshops (Regional). Some DICEs held before the name was in use are counted as DICEs by judgment; the page's source lists them.
- **Online events:** one small icon per online event fills a band across the top of the map, row by row, as the timeline plays.
- **Timeline:** press play to animate from January 2016 through the events scheduled for late 2026, or drag the slider to any date.
- **Starting from:** the menu beside the title picks a start year. Events before January 1 of that year are left out, and the timeline begins there. The choice is kept in the address, e.g. https://lengelhardt.github.io/picup_map/?from=2023, so a link can open on it. Ticks mark in-person events (teal) and online events (green).
- **Running totals:** in-person events, places, DICEs, SLICEs and online events up to the chosen date.
- **Side panels:** the most recent in-person event and the latest online events.

Hover over, or tap, a marker to list the events held there.

## Data

Events are taken from the PICUP Events page at [compadre.org/picup/events](https://www.compadre.org/picup/events/), read December 4, 2026. The page is a snapshot and does not update itself.

## Credits and license

Created by Larry Engelhardt, Francis Marion University, with Claude (Anthropic), 2026. The PICUP logo and name belong to the PICUP project.

This work is licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/). See [LICENSE](LICENSE).
