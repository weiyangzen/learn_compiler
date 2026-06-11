# Research: sources/llvm-project/llvm/tools/llvm-cov/CoverageExporterLcov.cpp

Source group: `group-007199-0f29a9105884`
Grouped report: `Docs/researches/groups/group-007199-0f29a9105884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cov/CoverageExporterLcov.cpp`
- Purpose: emits coverage data in LCOV tracefile format.
- Important symbols/configuration: `NestedCountedRegion` carries branch region plus nested expansion path and stable original position; helpers render `FN`, `FNDA`, `DA`, `BRDA`, summary counters, and whole-file records.
- Dependencies: uses coverage mapping, file summaries from `CoverageReport`, and nested expansion traversal logic.
- Integration role: translates LLVM’s richer branch/expansion model into LCOV’s line/pair/branch indexing, optionally unifying instantiations and optionally skipping functions/branches/details.
- Risks and study notes: branch export is the trickiest part because nested macro/template expansions are flattened into per-line LCOV pairs; `combineInstanceCounts()` merges adjacent same-path branches only after sorting, so ordering semantics matter for correctness.
