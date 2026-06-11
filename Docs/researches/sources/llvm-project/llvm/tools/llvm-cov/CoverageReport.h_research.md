# Research: sources/llvm-project/llvm/tools/llvm-cov/CoverageReport.h

Source group: `group-007199-0f29a9105884`
Grouped report: `Docs/researches/groups/group-007199-0f29a9105884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cov/CoverageReport.h`
- Purpose: declarations for summary-report generation and directory-level aggregation.
- Important symbols/configuration: `CoverageReport` rendering APIs, static `prepareFileReports()` / `prepareSingleFileReport()`, and abstract `DirectoryCoverageReport` with `generateSubDirectoryReport()`.
- Dependencies: uses filters, summary info, view options, and maps.
- Integration role: central summary abstraction used by both interactive report printing and export backends.
- Risks and study notes: `DirectoryCoverageReport` keeps recursion state (`TPool`, `LCPStack`) as members to simplify async recursion; subclasses must treat that shared mutable state carefully.
