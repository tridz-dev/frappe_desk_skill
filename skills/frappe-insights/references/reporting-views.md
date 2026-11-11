# Reporting SQL views for Insights

Pattern: expose curated, read-only SQL views as Insights tables (instead of base tables) and build charts on them. Pairs with the allowlist in [permissions-and-safety.md](permissions-and-safety.md). Views are plain (not materialised); check query time on realistic row counts early.

## Design rules
- One row per grain (entity x day, etc.), a tenant/programme/company column in every grouping, and never an aggregate across tenants: tenants may have different currencies, exponents and zones. Make the tenant filter required in the dashboard.
- Name them with a fixed prefix and list them in ONE constant; the permission allowlist, the view creator, the catalog file and the tests must all equal that list (assert this in a test).
- Create fail-soft (one bad view must not block migrate), drop on uninstall (`DROP VIEW IF EXISTS`), recreate on migrate. CREATE VIEW commits implicitly; acceptable in `after_migrate`.

## Money
Store or expose minor units (integer) plus an `exponent`/`minor_factor` column. Derive the exponent from ONE source, the same code your reports use, generated into the SQL as a constant `CASE UPPER(currency) WHEN IN (...) THEN 0 WHEN IN (...) THEN 3 ELSE 2 END` (ISO list, not user data). Do not read it from a currency table whose fixtures differ from ISO (for example a currency shipped with 100 fraction units that ISO defines as 0). Test that the generated lists equal the code constants. Use `COALESCE(x, 0) = 0` for "unset", not `x = 0` (NULL slips through).

## Local-day columns
Bucket in the tenant's zone with `CONVERT_TZ(ts, '<site zone>', '<tenant zone>')`.
- Named zones return NULL unless the MariaDB `mysql.time_zone*` tables are loaded, or if the zone string is invalid. All rows then collapse into one NULL day, and CASE bands silently fall to ELSE.
- Probe at creation: `SELECT CONVERT_TZ('2026-01-01','UTC','Asia/Kolkata')`. If NULL (or error), log, create no views and keep dashboards off; drop stale views from an earlier migrate so the gate really holds.
- Add an explicit `WHEN <derived> IS NULL THEN 'unknown_tz'` band and wrap derived booleans in `COALESCE(...,0)`.
- Validate any zone interpolated into SQL with `^[A-Za-z0-9_+\-/]{1,64}$` and `zoneinfo.ZoneInfo(tz)`, else fall back to UTC and log. The site zone baked in at migrate goes stale if System Settings changes: recreate on change or document a re-migrate.
- DST is correct with tz tables loaded; the repeated fall-back hour stays within one day.
- Expose the local-day column (for example `<tenant>_day`) and filter dashboards on it with explicit dates; relative filters use the site zone.

## Masked identifiers and forbidden columns
- Never select raw phone, email, identity hash, free-text reason, payload, consent evidence, token, OTP or provider reference columns.
- Mask in the view with the same rule as your reports, for example `CASE WHEN COALESCE(mobile,'')='' THEN '' ELSE CONCAT('***', RIGHT(REGEXP_REPLACE(mobile,'[^0-9]',''),4)) END`. Do not use `REPEAT('*', len-4)`: it leaks length and shows short values whole. Return '' for synthetic or test rows. Edge: a value with no digits should give '' too (test `REGEXP_REPLACE(...)=''`).
- Pure test: grep every view's SQL for a FORBIDDEN_COLUMNS list (word boundaries) and fail on a match; extend the list whenever a sensitive column is added to a base table.

## Joins
LEFT JOIN when the parent row may be missing or deleted (INNER silently drops logs); rows with a NULL tenant fall into one NULL bucket that must never be shown, and the required tenant filter excludes it. Confirm a status column really holds a stage (for example read receipts) before building a funnel stage on it.

## Counts-only health views
Integration or ingestion health (events, deliveries, failures, backlog, usage vs plan) is safe as counts by status and day. Expose no payload, URL, key, secret or recipient columns.

## Catalog typing
A `COUNT(*)` column in a view must be typed Integer in the catalog. Typed String it triggers L20 when charted with sum/avg ([offline-lint-and-ci.md](offline-lint-and-ci.md)).
