# Research: sources/llvm-project/llvm/tools/llvm-cov/CoverageSummaryInfo.h

Source group: `group-007199-0f29a9105884`
Grouped report: `Docs/researches/groups/group-007199-0f29a9105884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cov/CoverageSummaryInfo.h`
- Purpose: data model for region, line, branch, MC/DC, function, and file coverage summaries plus demangling cache.
- Important symbols/configuration: metric classes expose additive `operator+=`, `merge()`, count accessors, and percentage computation; `FunctionCoverageSummary` and `FileCoverageSummary` compose those metrics; `DemangleCache` maps mangled to demangled names.
- Dependencies: includes `CoverageMapping.h` and `raw_ostream.h`.
- Integration role: shared vocabulary for all coverage renderers, filters, and exporters.
- Risks and study notes: additive accumulation and `merge()` have distinct semantics and are used differently across file totals vs instantiation groups; percentages guard division by zero but assert against over-counting.
