# Permission pitfalls and a safe-exposure checklist

Extends [permissions.md](permissions.md) (mechanics). This file is the design-level warning list from building reporting dashboards on sensitive data. Source-reading level unless marked; prove each item on a disposable bench before relying on it.

## The core risk
With Insights Settings permissions OFF (default), any `Insights User` can create a query or open Explore on the Site DB data source and read ANY table: contact details, message payloads, consent records, staff, users, across every tenant, programme or location. Dashboard-level masking does nothing against that. A dashboard is a view onto the data, not a boundary around it.

## Required before giving a non-admin Insights User
1. Insights Settings: permissions ON (and read back the value, see below).
2. An Insights Team for those users whose resources are an explicit allowlist: only the reporting views (exact names, not a prefix), never base tables.
3. Native SQL query type blocked for that team. There may be no per-team switch; if it cannot be blocked, fall back to Admin-only Insights and expose nobody else.
4. Tests (bench) call the Insights whitelisted APIs directly as that user, not only the UI route: create and run a query on a base table, a native SQL query, Explore, table/data-source listing, clone an admin's query and change its table, open another user's dashboard built on a base table, and a saved query on a base table shared by an admin. All must be denied; the allowlisted views must succeed. Check that the allowlist is enforced at execution time, not only when the schema is listed.
5. Repeat inside any desk-embedded surface (Tier B island): it must not widen access.

## Fail-open traps (always read back and verify)
- Setting a field that does not exist: `frappe.db.set_single_value("Insights Settings", "<wrong name>", 1)` writes a stray Singles row and raises nothing, so permissions stay OFF while the script reports success. Check `frappe.get_meta(doctype).has_field(name)` before writing and read the value back afterwards.
- Team child rows need the real `resource_type` (a DocType name such as `Insights Table v3`) and the table doc's name, not the SQL view name. Wrong values either fail the save (swallowed by a `try/except`) or match nothing.
- Never swallow errors into a green status. An installer that configures permissions must read back settings and team resources and return an explicit "unverified" (and expose nobody) until names are proven on a bench.
- Policy functions written in your own app ("who should get Insights") are models: they prove the model agrees with itself, not that Insights enforces anything. Only API-level tests on a bench count.
- Default the "is this user scoped" input to unknown and treat unknown as deny. A default of "unscoped" fails open.
- Admin roles bypass by design: Administrator, System Manager, Insights Admin and members of team `Admin`. A user with a low-privilege role plus an admin role is an admin; "deny wins" only applies among non-admin roles. Never give a restricted user an admin role.

## Viewer-blind views and row scope
Plain SQL views do not know the viewer, so per-user row scope (a location or branch restriction) cannot be done in a static view. Options: users with a row scope get no Insights (keep native scoped reports); or per-user team `table_restrictions` with an expression proven on a bench. Default to the first. Frappe User Permissions are ignored unless `apply_user_permissions` is on.

## Uninstall and residue
Removing your app should delete only the team and workbooks it created, not user clones. Do not switch `enable_permissions` off on uninstall: it is site-wide and may protect other apps. Document it as intended residue.

## Public links
Never publish a dashboard or chart with sensitive data (see permissions.md section 5).
