# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/operations/filter.ts

Source group: `group-007597-7acd75cba211`
Grouped report: `Docs/researches/groups/group-007597-7acd75cba211_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/operations/filter.ts`
- Purpose: defines the query-builder filter model (`UIFilter`), text/display parsing/formatting helpers, protobuf conversion, auto-grouping rules, and Mithril UI for filter chips/summary.
- Important symbols: `UIFilter` union; `formatFilterValue`; `normalizeDataGridFilter`; `isFilterDefinitionValid`; `parseFilterFromText`; `ALL_FILTER_OPS`; `createFiltersProto`; `createExperimentalFiltersProto`; `createAutoGroupedFiltersProto`; `formatFilterDetails`; `formatFilterSummary`.
- Dependencies: Mithril, `Chip`, `Intent`, `SqlValue`, `ColumnInfo`, datagrid `Filter`, `protos.PerfettoSqlStructuredQuery`, `ColumnName`.
- Integration role: bridges datagrid filters and structured-query filters, including conversion from UI objects into protobuf filter/group messages and rendering filter state back into node details.
- Risks: `normalizeDataGridFilter()` maps `'not glob'` to `'glob'` and explicitly loses negation; `parseFilterValue()` only parses a single scalar despite comments mentioning comma-separated arrays; protobuf generation rejects mixed-type `IN` arrays; bigint values are coerced to `number`, which can lose precision for large int64s.
- Study notes: equality filters on the same column are OR-grouped by `createAutoGroupedFiltersProto()`, while non-equality filters are AND-grouped; disabled filters are dropped at proto-generation time; filter toggling/removal in `formatFilterDetails()` is stateful and relies on object identity.
