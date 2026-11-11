# Offline lint, compile and CI gates

`lint` and `compile` need no network. Only `catalog`, `plan`, `apply`, `verify` (and `lint --catalog live`) do.

## Run offline with a catalog file (no bench)
```bash
FINSIGHTS=<this skill>/scripts/finsights      # a plain shell variable holding the script path; not an env contract
$FINSIGHTS --spec spec.yaml lint --strict --catalog catalog.json
$FINSIGHTS --spec spec.yaml compile --check workbook.json    # exit 1 on drift
```
`catalog.json` is `{"<table or view>": {"<column>": "String|Integer|Decimal|Date|Datetime|Time"}}` (see `tests/fixtures/catalog.json`). Without `--catalog`, finsights uses the spec's `catalog:` file, else `./finsights_catalog.json`, else skips catalog rules. For views, write the catalog by hand (or generate it from the view SQL) and commit it next to the specs: it is the offline stand-in for `catalog -o`.

## Lint warnings that surprise people
- **L20** (sum/avg over a non-numeric column, needs catalog): usually a wrong catalog type, typically a `COUNT(*)` view column typed String. Fix the catalog to Integer (the view returns an integer); do not change the chart.
- **L27** (Map/Bubble/Sankey): the chart type was never rendered on 3.15.x. Under `--strict` it fails the run; see [chart-types.md](chart-types.md).
- **L19** develop-only keys; **L05/L06/L08** unknown table/column (catalog required).

## Specs and workbooks in an app
- Keep specs (YAML) and compiled workbooks (JSON) in the app; the installer calls an idempotent apply (or `ship`), gated by `"insights" in frappe.get_installed_apps()` when Insights is optional. Prefer optional over `required_apps`: Insights is a heavy dependency and its version changes between Frappe releases.
- Detect desk tiers by feature, not version string ([desk-integration.md](desk-integration.md)); keep the URL link as the automatic fallback so one spec serves both tiers.

## CI gates (no site)
1. `lint --strict --catalog catalog.json`.
2. `compile --check` against the committed compiled files: the drift gate.
3. Test that the view list, permission allowlist, catalog keys and spec table names all match.
4. Forbidden-column grep over view SQL ([reporting-views.md](reporting-views.md)).

## Bench gates (site)
1. `plan` on a fresh site shows only creates; `apply --write` twice: the second run reports no changes.
2. Re-run after a server-side chart config rewrite (version drift) and confirm still idempotent.
3. `verify --min-rows 1` on every query. This proves rendering only, not correctness.

## Golden dataset testing
Seed a deterministic fixture (fixed ids and timestamps, tagged so it can be removed) with hand-computed expected values in a JSON file. Assert the SAME numbers against both the native report and the Insights view/query, because parity with a report only proves agreement. Cover: minor units, two zones, a non-2-decimal currency, a filter at the day edge, a missing tenant filter (no data or an error, never a cross-tenant sum), and uninstall with a user-cloned dashboard (clone survives). Keep a pure harness (no site) that computes expected values from the fixture, so view SQL logic is testable as text and bench tests only assert equality.
