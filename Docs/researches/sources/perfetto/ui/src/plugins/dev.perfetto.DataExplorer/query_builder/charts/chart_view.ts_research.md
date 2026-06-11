# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/charts/chart_view.ts

Source group: `group-007591-9b529bd77b07`
Grouped report: `Docs/researches/groups/group-007591-9b529bd77b07_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/charts/chart_view.ts`
- Purpose: Mithril component for displaying, editing, resizing, adding, duplicating, deleting, and reordering charts attached to a `VisualisationNode`.
- Important symbols/configuration: `ChartViewAttrs`, internal `ChartViewState`, `resolveTableName`, `ensureLoader`, `getGridClass`, `getDefaultChartWidth`, `editingChartId`, drag/drop state, `tableName`.
- Dependencies/integration: uses `VisualisationNode` chart APIs, `QueryExecutionService.getTableName`, chart renderers/config popup/type picker, `ResizeHandle`, `Card`, `Popup`, `Button`, and `EmptyState`.
- Behavior: lazily resolves the materialized table name, recreates loaders when config-derived cache keys change, and renders a chart grid whose layout depends on chart count. Each chart card supports inline rename and horizontal width resizing.
- Risks: table-name resolution is async and eventually consistent; repeated redraws rely on the `isResolvingTableName` flag to avoid overlap. Loaders are keyed by config id, so incorrect id reuse would leak state across charts.
- Study notes: charts without `column` show an inline column picker rather than a broken chart; custom widths are stored per-chart via `widthPx`.
