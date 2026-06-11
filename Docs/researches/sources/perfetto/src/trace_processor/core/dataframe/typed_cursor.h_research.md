# Research: sources/perfetto/src/trace_processor/core/dataframe/typed_cursor.h

Source group: `group-007499-ccaa24c4f4fe`
Grouped report: `Docs/researches/groups/group-007499-ccaa24c4f4fe_research.md`

## `sources/perfetto/src/trace_processor/core/dataframe/typed_cursor.h`
- Purpose: typed façade over `Cursor` that provides typed cell access/mutation and typed filter value setup for prepared dataframe queries.
- Important symbols: `FilterValue` variant supports `nullptr_t`, `int64_t`, `double`, `const char*`; nested `Fetcher` implements `ValueFetcher`; `SetFilterValueUnchecked`, `SetFilterValueListUnchecked`, `ExecuteUnchecked`, `GetCellUnchecked`, and `SetCellUnchecked`.
- Dependencies: uses dataframe query specs, `Cursor`, `ValueFetcher`, `Slab`, and direct access to `Dataframe` internals such as `column_ptrs_` and `non_column_mutations_`.
- Integration role: callers can construct it with mutable or const `Dataframe*`; it tracks mutation counters for all filter/sort columns and only re-plans when relevant state changed.
- Risks: many APIs are explicitly `Unchecked`; wrong filter index or stale caller-owned list memory will not be guarded. `SetCellUnchecked` uses `const_cast` after only a debug check on `mutable_`, so misuse in release builds would be dangerous.
- Study notes: `FilterValueListState` is intentionally zero-allocation and caller-owned, which matters for repeated `IN` filters.
