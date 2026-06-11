# Research: sources/perfetto/ui/src/components/widgets/datagrid/in_memory_data_source.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/in_memory_data_source.ts`
- Purpose: `InMemoryDataSource` implements `DataSource` over preloaded `Row[]`, supporting flat-mode filtering, projection-to-aliases, sorting, distinct-value lookup, parameter-key discovery, and export without SQL execution.
- Key symbols: `useRows()` caches by columns/filters/sort; `applyFilters()` supports scalar ops, `glob`, `in`, null checks; `applySorting()` handles `number`, `bigint`, `string`, `Uint8Array`; helpers `valuesEqual()` and `compareNumeric()` define equality/ordering semantics.
- Integration: mirrors SQL datasource behavior by projecting `field -> alias`, uses `QueryResult`/`DataSourceRows` shapes, and depends on shared datagrid model types plus `stringifyJsonWithBigints` for filter cache comparison.
- Risks / study notes: `aggregateSummariesCache` is cleared/read but never populated here, so summaries appear effectively unimplemented; bigint comparisons convert differences to `Number`, which can overflow/lose precision; glob conversion is simplistic and may mishandle regex metacharacters beyond `*`, `?`, `[!]`.
