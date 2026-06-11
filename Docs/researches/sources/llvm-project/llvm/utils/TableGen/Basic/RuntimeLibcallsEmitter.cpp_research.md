# Research: sources/llvm-project/llvm/utils/TableGen/Basic/RuntimeLibcallsEmitter.cpp

Source group: `group-007274-58ff72d48b92`
Grouped report: `Docs/researches/groups/group-007274-58ff72d48b92_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Basic/RuntimeLibcallsEmitter.cpp`
- Purpose: `gen-runtime-libcalls` backend generating runtime-libcall enums, string tables, perfect-hash lookup by implementation name, reverse mappings, and target runtime-library selection code.
- Important symbols: `RuntimeLibcallEmitter`, `PredicateWithCC`, `emitGetRuntimeLibcallEnum`, `emitGetInitRuntimeLibcallNames`, `emitNameMatchHashTable`, `computePerfectHashParameters`, `constructPerfectHashTable`, `emitSystemRuntimeLibrarySetCalls`.
- Dependencies/integration/risk/study notes: relies on `RuntimeLibcalls`, `SetTheory`, `StringToOffsetTable`, `xxh3_64bits`, and record-driven predicates/calling conventions; perfect-hash lookup is collision-bounded rather than mathematically perfect, with a fast size precheck for misses; risks include conflicting implementations for the same provided libcall, fragile predicate/CC grouping, and emitted control flow that depends on top-level and subset predicates being mutually coherent.
