# Research: sources/perfetto/ui/src/components/widgets/datagrid/in_memory_data_source_unittest.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/in_memory_data_source_unittest.ts`
- Purpose: validates flat in-memory datagrid behavior across initialization, filtering, sorting, combined operations, cache reuse, and empty datasets.
- Key symbols: `sampleData` mixes `number`, `bigint`, `null`, and `Uint8Array`; `makeModel()` produces `FlatModel`; tests assert ordering, row counts, and cache identity (`result1.rows === result2.rows`) for unchanged inputs.
- Integration: acts as executable spec for `InMemoryDataSource` semantics, especially null ordering, stable sort expectations, and alias-preserving default columns.
- Risks / study notes: there is no test for aggregate summaries, `useDistinctValues()`, or `useParameterKeys()`, which matches the apparent summary gap in implementation; stable-sort expectations rely on JS engine sort stability.
