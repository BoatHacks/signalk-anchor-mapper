# Changelog

## 0.2.2 (2026-12-23)

- Seeding from the tracks plugin no longer loses most of a vessel's history after a server restart. A stale position the server replays on subscribe (for example one restored by the QuestDB plugin at start) counted as the first live fix, so only history older than it was kept, leaving a gap of hours that hid long stays. Seeded and live fixes are now merged by time
- Swing circles and areas now hold every position of the stay, not just the dense part. A boat that lay to one side most of the time and swung the other way now and then had those positions cut off (the radius was a 95th percentile of the trimmed core, the area a 95% ellipse around it). The radius now reaches the farthest fix and the area ellipse is centred in the middle of the stay and grown to hold every fix; the approach, departure and lone GPS jumps are left out. Tags and the still rules are unchanged
- Vessel names now show in the `anchored-vessels` features and in alert messages. The server keeps `name` as a plain string, which was read as `{ value }` and came out empty

## 0.2.1 (2026-11-19)

- Fewer false estimates for berthed boats and boats on land: a small occupied area (semi-major axis up to 25 m) from a vessel that sends no heading is now treated as sitting still, not as an area estimate. Class B GPS jitter in a marina reaches 9 to 12 m and used to pass the 8 m "still" cut

## 0.2.0 (2026-11-19)

- Overlap and drag alerts as SignalK notifications on the own vessel (`notifications.anchorMapper.overlap.<mmsi>`, `.dragging.<mmsi>`). Overlap warns when another boat's swing circle comes within a margin of yours; drag alarms when an anchored boat stays outside its swing circle plus a margin, with a sound alarm only near your own anchor. Advisory only, not an anchor watch
- Alerts only on strong estimates by default; boats leaving under way are not reported as dragging; a boat sitting still outside its circle is not either; an "Alerts" settings group
- Active alerts on each `anchored-vessels` feature (`alerts`), drawn orange and red in the webapp and the Freeboard layer
- Stopping the plugin clears the anchor data it published on other vessels and sets its notifications to normal
- The publisher moved out of `index.js` into `src/publish.js` (no other change)

## 0.1.0 (never released separately)

- Initial scaffold: stationary-episode detection, trimmed circle fit, "possibly-moored" and "possible-mooring-buoy" tags
- Publishes `navigation.anchor.position`, `navigation.anchor.maxRadius` and `navigation.anchor.estimate` per anchored vessel
- Read-only `anchored-vessels` resource provider (GeoJSON)
- Leaflet webapp with OpenStreetMap and OpenSeaMap layers
- Webapp opens centred on the own vessel's position, with a marker for it; falls back to the estimates, then a world view, when there is no position
- Freeboard-SK (3.4+) layer "Anchored vessels": swing circles and area ellipses on Freeboard's chart through a plotter extension data overlay, refreshed every minute, night-mode colours, and an "Anchor estimate" details window from the anchor dot or an AIS vessel's popover
- Shapes and colours shared between the webapp and Freeboard (`public/shapes.js`); weak fits drawn dotted
- Webapp: legend, and the own anchor with its alarm radius
- After a restart, the track history is seeded from the tracks plugin (Signal K 2.33+ Track API, @signalk/tracks-plugin 3+), so estimates come back within seconds instead of after the minimum dwell. The plugin status says when there was no history to seed from
