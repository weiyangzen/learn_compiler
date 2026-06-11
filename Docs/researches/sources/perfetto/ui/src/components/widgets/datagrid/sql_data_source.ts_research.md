# Research: sources/perfetto/ui/src/components/widgets/datagrid/sql_data_source.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/sql_data_source.ts`
- Purpose: top-level SQL-backed `DataSource` wrapper that dispatches to flat, pivot, or tree engines and centralizes preamble execution plus distinct/parameter-key queries.
- Key symbols: `DatagridEngineSQLConfig`, `SQLDataSource`, `usePreamble()`, `distinctValuesSlot`, `parameterKeysSlot`, and engine-specific members `flatEngine`, `pivotEngine`, `treeEngine`.
- Integration: depends on `Engine`, `QuerySlot`, `SerialTaskQueue`, `SQLSchemaResolver`, and schema metadata; `useRows()` blocks downstream queries until optional preamble completes.
- Risks / study notes: `useDistinctValues()` orders by raw SQL `ORDER BY 1`, so semantics differ from in-memory sort rules; resolver fallbacks to raw column names can be useful but also make bad schema definitions harder to detect early.
