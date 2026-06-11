# Research: sources/perfetto/ui/src/bigtrace/pages/settings_page.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/pages/settings_page.ts`
Settings screen for endpoint plus backend-derived execution/metadata filters. `SettingsPage` loads settings on init, groups by display category, supports search, adds metadata reload affordances, and renders status/error callouts driven by `bigTraceSettingsStorage`. Main study note: “General” is always forced so endpoint remains reachable; risk is category logic relying on display-name rewriting and loader flags rather than normalized category objects.
