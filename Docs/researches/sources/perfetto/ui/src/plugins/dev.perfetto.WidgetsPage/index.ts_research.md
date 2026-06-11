# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/index.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/index.ts`
- Purpose: plugin entrypoint registering the widgets showcase page and sidebar link.
- Important symbols: default exported `PerfettoPlugin`, static `id = 'dev.perfetto.WidgetsPage'`, `onActivate(app)`, route `/widgets`, sidebar item in `settings`.
- Dependencies/integration: imports plugin stylesheet, Mithril, `App`, `PerfettoPlugin`, and `WidgetsPage`; integrates with `app.pages` and `app.sidebar`.
- Risks/study notes: activation is page-registration only; no trace-time state. Route-to-component handoff is a simple `render: (subpage) => m(WidgetsPage, {app, subpage})`.
