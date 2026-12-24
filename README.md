# Singapore bus chase · 23 December 2026

[Explore the interactive map](https://yifei.sg/singapore-bus-chase-2026/)

This independent reconstruction follows the bus across Singapore from the PIE near Bukit Timah to Changi, Tuas and the BKE near Mandai. Select a numbered event on the map to jump to its reported time and see its approximate coordinates. Move the slider to explore the route minute by minute. Pinch to zoom or use Ctrl/⌘ with the mouse wheel. On mobile, tap a pin to see the event. Its label also appears when the slider is within 2 km of it along the reconstructed route.

**All positions are approximate.** The [Singapore Police Force map published by AsiaOne](https://media.asiaone.com/sites/default/files/inline-images/Police%20bus%20chase%20map_0.png) gives four event times in Singapore time (UTC+8).

| Time | Reported event |
| --- | --- |
| 18:52 | First 999 call near PIE Exit 24 |
| Around 19:08 | Traffic Police began following the bus on the PIE before the Paya Lebar Road exit |
| Around 20:46 | Collisions reported on the CTE between Moulmein Road and Jalan Bahagia |
| By 21:10 | Bus stopped on the BKE near the Mandai exit |

## Method and limits

The reconstruction follows mapped roads where the published route is clear. Dashed lines mark uncertain turns around Kallang and Tuas. The overview offsets the two AYE passes to show both directions.

The model treats the four reported times as fixed and assumes constant speed between consecutive events. It estimates position by distance along the route. The first time marks the call, and the model uses 21:10 as the endpoint. No vehicle GPS data was available. Timing uncertainty is greatest during the 98 minutes between 19:08 and 20:46.

## Embed the map

[Preview the embed](https://yifei.sg/singapore-bus-chase-2026/?embed=1) or copy this HTML. The wrapper sizes the iframe to its column. The embed includes the legend, interactive map and timeline. Event positions are approximate and intermediate times are estimates.

```html
<div style="container-type:inline-size;max-width:1600px">
  <iframe src="https://yifei.sg/singapore-bus-chase-2026/?embed=1"
    title="Singapore bus chase, 23 December 2026 — reconstructed route and estimated positions"
    loading="lazy"
    style="display:block;width:100%;height:calc(52.25cqw + 268px);border:0"></iframe>
</div>
```

## Files

- [PNG](singapore-route.png) — 4800 × 3489 overview with event annotations.
- [CSV](route-by-minute.csv) — 139 one-minute samples, including both endpoints. The time and position basis columns describe uncertainty.
- [GeoJSON](route.geojson) — eight route segments and 23 waypoints in WGS84 longitude, latitude order. Each segment includes elapsed minutes from 18:52 for each vertex. Waypoint times are rounded to the nearest minute, so positions can differ slightly from the CSV.

Open `index.html` in a browser to use the map offline. GitHub Pages publishes the repository root on `main` without a build step. Download links use the adjacent data files.

## Sources

- [Singapore Police Force statement](https://www.police.gov.sg/media-hub/news/2026/12/20261224_man-shot-in-incident-involving-private-bus-along-expressways)
- [AsiaOne coverage of the police briefing](https://www.asiaone.com/singapore/bus-chase-multiple-collisions-police)
- [The Straits Times route graphic and reporting](https://www.straitstimes.com/singapore/police-shot-at-rogue-bus-driver-to-prevent-him-from-causing-more-harm-shanmugam)
- Roads and coastline © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), via [BBBike](https://download.bbbike.org/osm/bbbike/Singapore/) and [Geofabrik](https://download.geofabrik.de/asia/malaysia-singapore-brunei.html). OpenStreetMap-derived data is available under the [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/).
