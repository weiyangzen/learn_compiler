# Research: sources/perfetto/ui/src/components/widgets/sql/pivot_table/ids_unittest.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/pivot_table/ids_unittest.ts`
- Purpose: regression coverage for aggregation ID uniqueness and builtin-count labeling.
- Key symbols: `builtinCount()`, `countOfDur()`, and the collision regression tied to Perfetto issue `#4671`.
- Integration: protects `ids.ts` plus `expandAggregations()` behavior used by pivot-table state/tree construction.
- Risks / study notes: tests are narrowly scoped but high-value because ID collisions silently corrupt aggregation totals.
