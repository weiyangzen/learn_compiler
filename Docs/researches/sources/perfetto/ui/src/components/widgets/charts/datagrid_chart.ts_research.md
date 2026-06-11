# Research: sources/perfetto/ui/src/components/widgets/charts/datagrid_chart.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/datagrid_chart.ts`
- Purpose: wraps the existing `DataGrid` as a chart-like widget for tabular outputs.
- Important symbols/config: `DatagridChartData`, `DatagridChartAttrs`, `buildSchemaFromColumns()`.
- Dependencies: `DataGrid`, `SchemaRegistry`, query-result `Row`.
- Integration role: lets chart surfaces fall back to raw tables while reusing Perfetto’s datagrid renderer.
- Risks: `onRowClick` attr is declared but not wired into `DataGrid` here. Returning `undefined` for loading and empty states means no spinner/empty UI unlike ECharts-based widgets.
- Study notes: readonly row arrays are cast to mutable because `DataGrid` only reads them.
