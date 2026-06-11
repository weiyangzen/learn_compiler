# Research: sources/perfetto/src/trace_processor/core/dataframe/dataframe.h

Source group: `group-007498-8d5fdbc15b96`
Grouped report: `Docs/researches/groups/group-007498-8d5fdbc15b96_research.md`

## `sources/perfetto/src/trace_processor/core/dataframe/dataframe.h`
- Purpose: declares the columnar dataframe abstraction, typed mutation/access APIs, query planning entrypoints, and the nested public `QueryPlan` wrapper.
- Important symbols: `Dataframe::QueryPlan` exposes serialize/deserialize/testing/estimate helpers; `InsertUnchecked`, `GetCellUnchecked`, `SetCellUnchecked`, and runtime `GetCell` provide typed and dynamic access; `PrepareCursor` binds a compiled plan to a `Cursor`; private helpers encode null-handling and storage access logic.
- Dependencies: dataframe specs/types, cursor, query plan, `StringPool`, `BitVector`, and Perfetto status/logging primitives.
- Integration role: this is the public API surface tying together data storage, mutation, planning, and execution. It also exposes legacy hooks (`GetNullabilityLegacy`, `SetCellUncheckedLegacy`, `IndexOfColumnLegacy`) for older call sites.
- Risks: many APIs are intentionally unchecked or DCHECK-only and rely on caller-supplied typed specs matching actual storage; random access on plain `SparseNull` is forbidden and can fatal; `SetCellUncheckedInternal` for sparse-null columns uses `memmove` and manual prefix-popcount maintenance, so correctness depends on tight invariants; `cols_used_bitmap` is only 64 bits, limiting direct per-column selection encoding.
- Study notes: string nulls have a dual legacy representation (`std::nullopt` and `StringPool::Id::Null()`), and this file explicitly normalizes on write plus DCHECKs on read to preserve internal consistency.
