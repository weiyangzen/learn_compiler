# Research: sources/llvm-project/llvm/tools/llvm-cov/CoverageFilters.cpp

Source group: `group-007199-0f29a9105884`
Grouped report: `Docs/researches/groups/group-007199-0f29a9105884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cov/CoverageFilters.cpp`
- Purpose: implements function-name, regex, allowlist, and numeric-threshold filters used by reporting and source selection.
- Important symbols/configuration: `NameCoverageFilter`, `NameRegexCoverageFilter`, `NameAllowlistCoverageFilter`, `RegionCoverageFilter`, `LineCoverageFilter`, plus OR-combining `CoverageFilters` and AND-combining `CoverageFiltersMatchAll`.
- Dependencies: uses `Regex`, `SpecialCaseList`, and `FunctionCoverageSummary::get()` for percentage-based filters.
- Integration role: filter instances are assembled by `CodeCoverageTool` from CLI options and later applied during file/function report generation and source collection.
- Risks and study notes: `NameRegexCoverageFilter::matchesFilename()` returns `regex_match` for exclude mode and `!regex_match` for include mode, which is counterintuitive but matches its use as a “should skip?” predicate in callers; regex objects are reconstructed on every match.
