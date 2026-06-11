# Research: sources/perfetto/ui/src/components/widgets/datagrid/sql_data_source/flat.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/sql_data_source/flat.ts`
- Purpose: implements flat SQL datagrid queries, row counting, pagination, sorting, export, and aggregate summary queries.
- Key symbols: `SQLDataSourceFlat`, `getRows()`, `getSummaries()`, `buildQuery()`, and helpers `buildSelectClause`, `addFromClause`, `addFilterClause`, `addOrderByClause`, `addPaginationClause`.
- Integration: uses `SQLSchemaResolver` for joins/path resolution, `filterToSql()` for WHERE generation, `toAlias()` for safe display aliases, and `runQueryForQueryTable()` to materialize rows.
- Risks / study notes: `ORDER BY ${sort.alias}` relies on selected aliases being valid in SQL output; filters are serialized using their SQL string form, which is practical for cache keys but ties cache identity to SQL rendering details.
