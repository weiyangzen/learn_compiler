# Research: sources/perfetto/src/trace_processor/core/dataframe/typed_cursor.cc

Source group: `group-007499-ccaa24c4f4fe`
Grouped report: `Docs/researches/groups/group-007499-ccaa24c4f4fe_research.md`

## `sources/perfetto/src/trace_processor/core/dataframe/typed_cursor.cc`
- Purpose: implements `TypedCursor` execution and cursor re-preparation when underlying dataframe/query metadata changed.
- Important symbols: `ExecuteUnchecked()` lazily rebuilds the prepared cursor if mutation counts changed; `PrepareCursorInternal()` calls `dataframe_->PlanQuery(...)`, `PrepareCursor(...)`, rebuilds `filter_value_mapping_`, and clears filter state arrays.
- Dependencies: relies on `Dataframe::PlanQuery`, `Dataframe::PrepareCursor`, `Cursor<Fetcher>`, and mutation tracking exposed by `TypedCursor`.
- Integration role: this is the runtime bridge from typed filter setters to the generic cursor execution engine; it caches query plans until column/non-column mutation counters change.
- Risks: `PERFETTO_CHECK(plan.ok())` makes planning failure fatal here rather than recoverable; reprepare resets all filter values/list states, so callers must set filters again after `Reset()` or a mutation-triggered rebuild.
- Study notes: `source_index -> value_index` remapping is key because planned filters may reorder/drop input filters.
