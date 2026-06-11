# Research: sources/llvm-project/llvm/tools/llvm-cov/CoverageReport.cpp

Source group: `group-007199-0f29a9105884`
Grouped report: `Docs/researches/groups/group-007199-0f29a9105884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cov/CoverageReport.cpp`
- Purpose: renders text summary tables for file/function coverage and prepares aggregate file/directory summaries.
- Important symbols/configuration: local `Column` formatter, global column-width tables, `determineCoveragePercentageColor()`, longest-common-prefix helpers for trimming path prefixes, and `CoverageReport::prepareFileReports()`.
- Dependencies: uses summary structures, rendering/color helpers, path utilities, and thread pools.
- Integration role: computes per-file summaries from instantiation groups, prints file/function tables with optional region/branch/MC/DC columns, and provides the summary engine reused by exporters.
- Risks and study notes: `prepareFileReports()` asynchronously fills `FileReports.back()` immediately after `emplace_back`, so vector reservation is critical to avoid reallocation invalidation; directory reporting uses a template-method pattern via `DirectoryCoverageReport::generateSubDirectoryReport()` for alternate output backends.
