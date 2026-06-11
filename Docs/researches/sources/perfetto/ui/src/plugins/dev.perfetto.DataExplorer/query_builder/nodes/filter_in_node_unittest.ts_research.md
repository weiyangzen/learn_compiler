# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/filter_in_node_unittest.ts

Source group: `group-007594-ed34d123c962`
Grouped report: `Docs/researches/groups/group-007594-ed34d123c962_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/filter_in_node_unittest.ts`
- Purpose: verifies constructor state, schema passthrough, validation paths, structured-query generation, auto-suggestion, stale-column cleanup, clone, and serialization.
- Important assertions: node needs both inputs plus explicit `baseColumn` and `matchColumn`; output never includes match-side columns; `autoSuggestColumns()` only fills attrs when there is exactly one common column and must not overwrite explicit user choices.
- Dependencies: built on generic mock/connect helpers and structured-query-capable mocks.
- Integration role: documents the intended UX around column selection persistence and how topology changes should invalidate stale selections before propagating downstream.
- Risks/gaps: tests do not cover type mismatches between selected columns or downstream effects of `notifyNextNodes()`/`m.redraw()`; query assertions stop at proto field population, not execution semantics.
- Study notes: the suite shows that stale column cleanup is conservative when inputs are absent, leaving stored attrs untouched until a concrete input exists.
