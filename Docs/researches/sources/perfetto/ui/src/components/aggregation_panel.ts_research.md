# Research: sources/perfetto/ui/src/components/aggregation_panel.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/components/aggregation_panel.ts`
Generic UI panel for showing aggregated data in a `DataGrid` plus optional bar chart and controls. It converts `ColumnDef` or pivot models into `SchemaRegistry`, wires `DataGrid` controlled state, and provides duration/percent formatting helpers. Risks are mostly around format-hint conventions and renderer/value-formatter divergence.
