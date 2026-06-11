# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyCFGSort.cpp

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyCFGSort.cpp`
- Purpose: machine pass that reorders CFG blocks into a topological, region-respecting order suitable for Wasm structured control flow.
- Important logic: computes predecessor counts while ignoring loop backedges, uses preferred and ready priority queues, tracks active loop/EH sort regions via `SortRegionInfo`, defers blocks not dominated by the current region header, updates terminators against original layout successors, and asserts strong region-nesting invariants in debug builds.
- Integration/risk/study notes: depends on dominators, loop info, `WebAssemblyExceptionInfo`, and `WebAssemblySortRegion`; EH-pad-first sorting is a deliberate heuristic to reduce unwind-target mismatches, and `-wasm-disable-ehpad-sort` exists only for testing those edge cases.
