# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Ftrace/ftrace_explorer.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Ftrace/ftrace_explorer.ts`
- Purpose: Mithril tab view for browsing, filtering, paginating, hovering, and exporting raw ftrace events.
- Important symbols:
  `FtraceExplorer`, `FtraceExplorerCache`, `getFtraceCounters`, `fetchFtraceEventCount`, `queryFtraceEvents`, export helpers.
- Dependencies: `SerialTaskQueue`/`QuerySlot` for declarative async fetching, `Grid`, `PopupMultiSelect`, `DataGridExportButton`, timeline hover APIs, SQL helpers.
- Integration role: the heavyweight inspection UI paired with the per-CPU ftrace tracks.
- Risks:
  SQL strings inline quoted event names via `'${s}'`; unusual event names could break query syntax if not sanitized upstream.
  `NOT IN ()` with empty lists depends on SQLite/TP tolerance.
  counter discovery query is called out as very slow on large traces.
  hover handling assumes virtualization offset math stays aligned with returned page.
- Study notes: CPU/event filters are exclusion-based in storage but shown as checked=included in the UI; export re-fetches all visible-window events, not just the current page.
