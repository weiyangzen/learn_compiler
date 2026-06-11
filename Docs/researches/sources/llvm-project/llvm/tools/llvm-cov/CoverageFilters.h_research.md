# Research: sources/llvm-project/llvm/tools/llvm-cov/CoverageFilters.h

Source group: `group-007199-0f29a9105884`
Grouped report: `Docs/researches/groups/group-007199-0f29a9105884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cov/CoverageFilters.h`
- Purpose: declarations for the coverage filter hierarchy.
- Important symbols/configuration: base `CoverageFilter`; string, regex, allowlist, region-threshold, and line-threshold specializations; template `StatisticThresholdFilter<T>`; `CoverageFilters` and `CoverageFiltersMatchAll`.
- Dependencies: forward-declares `SpecialCaseList`, `CoverageMapping`, and `FunctionRecord`.
- Integration role: provides the polymorphic filter API used across report generation, source collection, and function filtering.
- Risks and study notes: default base methods return `true`, so a misplaced base instance behaves as “match everything”; `CoverageFilters` means OR, while `CoverageFiltersMatchAll` means AND, which is important when reading caller intent.
