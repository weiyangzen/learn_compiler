# Research: sources/perfetto/ui/src/components/widgets/sql/table/filters.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/table/filters.ts`
- Purpose: defines reusable SQL-table filter objects, mutable filter collections with observers, and chip-bar rendering.
- Key symbols: `Filter`, `Filters`, `isFilterEqual()`, `areFiltersEqual()`, `renderFilters()`, and `StandardFilters`.
- Integration: shared by table and pivot-table state; filters carry both SQL op renderers and source `SqlColumn[]`, letting query builders substitute actual column SQL later.
- Risks / study notes: observer list is plain callbacks despite the comment mentioning `WeakRef`; equality relies on function identity for `op`, so semantically identical dynamically created filters compare unequal unless they share the same closure/function.
