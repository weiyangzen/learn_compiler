# Research: sources/perfetto/src/profiling/memory/unwinding_unittest.cc

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/unwinding_unittest.cc`
- Purpose: tests stack overlay memory, `/proc/self/maps` parsing, register capture offsets, real self-unwinding, forced reparse behavior, and alloc-record arena smoke behavior.
- Important symbols/config: `AssertFunctionOffset`, `UnsafeMemcpy`, `GetRecord`, tests `DoUnwind` and `DoUnwindReparse`.
- Dependencies/integration: uses live `/proc/self/{maps,mem}`, `unwindstack::AsmGetRegs`, `FDMaps`, `StackOverlayMemory`, and C++ demangling to validate first-frame function names.
- Risks/study notes: some tests are skipped under ASAN because `/proc/self/maps` semantics change; these are close to integration tests and rely on current toolchain/unwinder behavior.
