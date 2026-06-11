# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/results_panel.ts

Source group: `group-007597-7acd75cba211`
Grouped report: `Docs/researches/groups/group-007597-7acd75cba211_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/results_panel.ts`
- Purpose: renders query execution state, result tables/charts, filter-add hooks, export actions, and per-column cell rendering for the query builder.
- Important symbols: `ResultsPanel`; `ResultsPanelAttrs`; `getColumnType`; `createTimestampCellRenderer`; `createDurationCellRenderer`; `createIdCellRenderer`; `NAVIGABLE_TABLES`; `renderMenu`; `renderContent`.
- Dependencies: Mithril, `QueryResponse`, `DataGrid` and schema types, buttons/spinner/switch/menu widgets, `Query`/`QueryNode`, `FilterNode`, `VisualisationNode`, `ChartView`, `findErrors`, `normalizeDataGridFilter`, trace/time widgets, `SqlModules`, `QueryExecutionService`, Perfetto SQL type helpers.
- Integration role: this is the main result-view adapter between query execution state and UI, including grid schema construction from `finalCols`, timeline navigation from ID cells, join-column expansion menus, and forwarding DataGrid filter gestures back into query-builder filters.
- Risks: legacy filter-add path mutates `FilterNode` attrs via a cast; `normalizeDataGridFilter()` inherits the `'not glob'` semantics loss; join-column add-menu disable logic only checks raw existing column names, so same-name columns from distinct joins may be blocked; clipboard APIs assume browser availability.
- Study notes: `response + dataSource + validate()` is enough to show results even if `query` is absent; `VisualisationNode` bypasses the grid entirely; stale/manual execution state controls whether the panel shows data, spinner, or a prominent “Run Query” button.
