# Research: sources/perfetto/ui/src/components/details/sql_table_tab.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/details/sql_table_tab.ts`
- Purpose: opens an ephemeral “Table” details tab around `SqlTableState`, then lets the user branch into pivot, bar-chart, and histogram sub-tabs from selected columns.
- Important symbols: `AddSqlTableTabParams`, `addLegacyTableTab()`, private `SqlTableTab` class, `BarChartTabState`, `HistogramTabState`, `tableMenuItems()`, `getTableButtons()`.
- Dependencies/integration: resolves table metadata with `resolveTableDefinition`, renders `SqlTable`/`PivotTable`, uses `buildSqlQuery()` plus `SQLBarChartLoader`/`SQLHistogramLoader`, and reuses `AddDebugTrackMenu` plus `addEphemeralTab()` for navigation/debug workflows.
- Risks/study notes: chart loaders are disposed on query change/close but this tab class has no explicit unmount cleanup shown; histogram availability is gated by `isQuantitativeType()` but `undefined` column type is treated as allowed; bar-chart brushing converts `'(null)'` labels back to SQL `null` via `StandardFilters.valueIsOneOf()`.
