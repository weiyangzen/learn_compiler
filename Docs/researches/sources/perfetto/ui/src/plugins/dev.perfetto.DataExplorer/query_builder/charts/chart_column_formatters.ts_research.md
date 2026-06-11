# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/charts/chart_column_formatters.ts

Source group: `group-007591-9b529bd77b07`
Grouped report: `Docs/researches/groups/group-007591-9b529bd77b07_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/charts/chart_column_formatters.ts`
- Purpose: shared helpers for chart-oriented column typing and human-friendly formatting.
- Important symbols/configuration: `isIntegerColumn`, `getColumnTypeKind`, `getNumericFormatter`, `buildCellFormatters`.
- Dependencies/integration: depends on `ChartColumnProvider.sourceCols`, `underlyingSqlType`, `PerfettoSqlType`, and `Duration.humanise`; reused by chart renderers and likely datagrid/chart display paths.
- Behavior: only `timestamp` and `duration` kinds get special formatting; integer detection relies on `underlyingSqlType(...) === 'INTEGER'`.
- Risks: formatting assumes numeric inputs can be rounded to `bigint` for duration formatting; other numeric semantic types are ignored.
- Study notes: this file centralizes time-like formatting, so adding more semantic SQL types should likely start here.
