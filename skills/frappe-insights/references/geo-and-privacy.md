# Geo charts and privacy

## What the native Map is
Insights `Map` (3.15.x) is a region choropleth: `map_type` world (countries) or india (states), matched by region NAME. No tiles, no lat/lng markers, so it leaks nothing and cannot plot points. It was never rendered live ([chart-types.md](chart-types.md)); use `region_mappings` on develop to fix name mismatches.

## Point maps (outlets, branches)
- Default: an inline SVG bubble map in a custom HTML block or island: equirectangular fit to the points' own bounds, no tiles, fonts, scripts or external references (test that the output contains none), names HTML-escaped. Country or state shading ships GeoJSON as a static in-app asset, never fetched.
- Do not call third-party tile servers by default: every tile request leaks the viewer's IP and the viewed region. If needed later, a self-hosted tile URL behind a setting that is off by default, https only, with a visible notice.
- Round coordinates (for example 4 decimal places, about 10 m) for places; NULL them when unset, 0,0 or out of range (-90..90, -180..180; both or neither).
- Never expose person-level coordinates or addresses.
- Attribute activity to a place via a documented proxy (for example a record's current home place) and say it is a display proxy, not a permission boundary.

## Area density (people by area)
- Needs an opt-in, coarse area code (for example first 3 digits of a postal code or an outward code; never a full postcode or address), consent evidence stored outside the views, and a privacy notice. Collect only with a purpose-bound opt-in; honour withdrawal (an opt-in filter in the view makes it immediate).
- k-anonymity: aggregate by tenant x area, `HAVING COUNT(*) >= k` (for example 10) to drop small cells; NULL every secondary count below k so differencing cannot recover them; no date grain finer than keeps cells at k; no ids, phones, addresses or coordinates.
- Keep the view unregistered (not in the allowlist) and add a test that fails loudly if the person-level area fields appear without promoting it deliberately.
- Same suppression for hour x weekday or cohort grids: suppress cells below k when a place filter is on.

## Multi-tenant
Every geo view carries the tenant column and the dashboard requires the tenant filter; no cross-tenant sums.
