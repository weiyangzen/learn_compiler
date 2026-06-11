# Research: sources/perfetto/ui/src/components/widgets/datagrid/sql_data_source/group_by.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/sql_data_source/group_by.ts`
- Purpose: flat pivot/group-by datasource that issues ordinary `GROUP BY` SQL instead of hierarchical tree traversal.
- Key symbols: `SQLDataSourceGroupBy`, `buildGroupByQuery()`, `buildSummariesQuery()`, and exported `serializeFilters()`.
- Integration: consumes `PivotModel` and shared SQL helpers, producing row counts, grouped rows, summary rows, and exports for flat pivot display.
- Risks / study notes: sort always uses `COLLATE NOCASE`, which is helpful for strings but may be odd for numeric aggregate aliases; `GROUP BY` expressions are resolver output or raw fields, so schema drift can surface as SQL-time errors.
