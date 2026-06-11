# Research: sources/perfetto/src/trace_processor/core/interpreter/bytecode_interpreter_impl.cc

Source group: `group-007499-ccaa24c4f4fe`
Grouped report: `Docs/researches/groups/group-007499-ccaa24c4f4fe_research.md`

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_interpreter_impl.cc`
- Purpose: holds non-inline, heavier opcode implementations and helper algorithms for sorting, distinct, glob/regex filtering, tree compaction, and propagate-down tree aggregation.
- Important symbols: `SortRowLayoutImpl`, `FinalizeRanksInMapImpl`, `DistinctImpl`, `StringFilterGlobImpl`, `StringFilterRegexImpl`, `LimitOffsetIndices`, `CopySpanIntersectingRange`, `InitRankMap`, `CollectIdIntoRankMap`, `TranslateSparseNullIndices`, `StrideTranslateAndCopySparseNullIndices`, `FilterTreeState`, `PropagateTreeDown`.
- Dependencies: uses `StringPool`, `BitVector`, radix-sort helpers, regex/glob utilities, `FlatHashMap`, `TreeState`-related types, and scratch buffers stored in interpreter state.
- Integration role: offloads code-size-heavy logic from the header-only interpreter path while still operating on VM registers and bytecode-defined structs.
- Risks: several routines assume preallocated scratch buffers and valid tree invariants; mistakes here can corrupt in-place compaction. `DistinctImpl` hashes `string_view`s over row-layout bytes, so correctness depends on buffer immutability during dedup. Regex creation failure silently yields no matches.
- Study notes: tree support is entirely visible here: `BuildP2CFromTreeState` builds CSR-style parent-to-children caches, `FilterTreeState` reparents survivors, and `PropagateTreeDown` performs BFS-based downward aggregation for numeric storage types only.
