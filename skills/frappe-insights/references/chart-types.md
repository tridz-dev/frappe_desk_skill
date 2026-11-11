# Chart type inventory (what exists, what to never fake)

Complements [charts.md](charts.md) (config shapes). Verified against Insights 3.15.x (the `version-3` branch, Frappe v16) plus the develop branch docs. Do not invent a chart type: `chart_type` outside the enum is rejected by the frontend and by lint L09.

| Need | Type on 3.15.x | Render status | Notes |
|---|---|---|---|
| KPI, big number, sparkline, delta | `Number` | rendered live | develop-only keys (`number_format`, `window`, `layouts.sm`) are ignored: do not emit |
| Categories, stacked, grouped | `Bar` | rendered live | stacked by default; `split_by` for a second dimension |
| Leaderboard, horizontal bar | `Row` | rendered live | |
| Trend, area, smooth, mixed bar+line, dual axis | `Line` | rendered live (plain line); mixed and dual axis from source only | per-series `type` / `align: Right` have no spec key: they need hand-written config, so prefer two charts |
| Share of whole | `Donut` | one shipped template | keep to 6 slices or fewer |
| Stage drop-off | `Funnel` | one shipped template | ordered by value, descending: it is not an ordered pipeline |
| Detail list, pivot | `Table` | rendered live | non-empty `columns` = pivot; the only heatmap-like option on 3.15 (no colour scale) |
| Value by country or state | `Map` | types only, never rendered | region choropleth matched by region NAME (`map_type` world or india); NOT a marker or lat/lng map |
| Scatter with size | `Bubble` | types only, never rendered | |
| Flow between two dimensions | `Sankey` | types only, never rendered | |
| Heatmap | develop only | n/a on 3.15 | `Heatmap` exists on develop (x, y, value columns); finsights 3.15 does not compile it; use a pivot `Table` |

**Do not exist in any version**: treemap, gauge, radar, waterfall, candlestick, boxplot, marker or tile maps. Do not fake them. A stacked `Bar` is not a waterfall; label it as what it is, or omit the chart, or ship a custom HTML or inline-SVG block where the site has Tier B islands ([desk-integration.md](desk-integration.md)).

## Spec-emittable vs unverified
- Emittable and strict-lint clean: Number, Bar, Row, Line, Donut, Funnel, Table.
- `Map`, `Bubble`, `Sankey` compile, but lint L27 warns (config derived from type definitions, never rendered). `lint --strict` turns that warning into exit 1, so either keep them out of the spec, or render once on a bench, check the chart, and only then accept the warning knowingly. State "never rendered" in any plan that uses them.
- Develop-only keys in a v3 spec trip L19.

## Time and number caveats
- Insights relative date filters ("Last 30 days", "today") are evaluated in the site or server zone. A view that buckets in another zone must expose an explicit local-day column and filter on it with explicit dates ([reporting-views.md](reporting-views.md)).
- Money columns: expose minor units plus an exponent column, or divide in the view; do not format money with a fake decimal in the chart.
