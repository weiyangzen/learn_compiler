# Research: sources/llvm-project/llvm/tools/llvm-cov/CoverageSummaryInfo.cpp

Source group: `group-007199-0f29a9105884`
Grouped report: `Docs/researches/groups/group-007199-0f29a9105884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cov/CoverageSummaryInfo.cpp`
- Purpose: computes coverage metrics from raw coverage mapping data.
- Important symbols/configuration: `sumBranches()`, recursive `sumBranchExpansions()`, `sumMCDCPairs()`, `sumRegions()`, `CoverageDataSummary` ctor, and `FunctionCoverageSummary::get()` overloads.
- Dependencies: depends directly on `CoverageMapping`, `CoverageData`, `CountedRegion`, `ExpansionRecord`, `MCDCRecord`, and `InstantiationGroup`.
- Integration role: turns low-level mapped regions/branches/MC/DC data into reusable summary objects consumed by reports and exporters.
- Risks and study notes: branch coverage intentionally ignores folded true/false arms; instantiation-group merging uses `merge()` with per-metric maxima rather than sums, which prevents double-counting but means group percentages are “best combined coverage” rather than naive totals.
