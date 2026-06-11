# Research: sources/perfetto/ui/src/components/widgets/datagrid/data_source.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/data_source.ts`
Purpose: Type contract for DataGrid backends and the query models they accept. Important symbols: `DataSource`, `DataSourceModel` union (`FlatModel`, `PivotModel`, `TreeModel`), `DataSourceRows`; API follows a slot-like pattern where `use*` methods both return cached state and trigger fetches. Dependencies/integration: referenced across the whole datagrid stack and by SQL/in-memory implementations not shown here. Risks/study notes: this file is purely structural, but it encodes critical invariants such as alias-based sorting, pagination semantics, and mutually distinct flat/pivot/tree modes.
