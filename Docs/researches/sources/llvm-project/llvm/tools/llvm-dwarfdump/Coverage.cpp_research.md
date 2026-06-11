# Research: sources/llvm-project/llvm/tools/llvm-dwarfdump/Coverage.cpp

Source group: `group-007201-b776dc06ead5`
Grouped report: `Docs/researches/groups/group-007201-b776dc06ead5_research.md`

## `sources/llvm-project/llvm/tools/llvm-dwarfdump/Coverage.cpp`
- Purpose: computes per-variable source-line coverage from DWARF, optionally against a baseline object, and prints tabular coverage stats for `llvm-dwarfdump --show-variable-coverage`.
- Important symbols: `addLines()` maps address ranges to `(file,line)` pairs from `DWARFDebugLine`; `convertFileIndices()` canonicalizes per-CU file indices across compilations; `computeVariableCoverage()` intersects `DW_AT_location` ranges with parent scope ranges; `computeSubroutineCoverage()` subtracts inlined-subroutine lines from enclosing subroutine lines; `VarKey` identifies variables by linkage names + decl file/line; `showVariableCoverage()` drives baseline/current aggregation.
- Dependencies/integration: tightly coupled to `DWARFDie`, `DWARFContext`, line tables, and LLVM set ops (`set_intersect`, `set_subtract`); called from `llvm-dwarfdump.cpp` after object/context loading.
- Risks/study notes: identity uses linkage names and decl locations, so missing names drop variables entirely; baseline matching is heuristic, not DIE-offset based; parent/inlined traversal is recursive; line coverage depends on line-table fidelity and ignores line `0`; warnings go to `errs()` separately from main table.
