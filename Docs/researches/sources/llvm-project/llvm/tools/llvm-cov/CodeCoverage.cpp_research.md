# Research: sources/llvm-project/llvm/tools/llvm-cov/CodeCoverage.cpp

Source group: `group-007199-0f29a9105884`
Grouped report: `Docs/researches/groups/group-007199-0f29a9105884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cov/CodeCoverage.cpp`
- Purpose: main implementation of `llvm-cov` show/report/export behavior.
- Important symbols/configuration: `CodeCoverageTool` owns CLI-parsed state such as object files, source files, path remappings, filename/function filters, demangler cache, build-ID fetcher, and rendering/export options; `run()` defines the shared option surface for all subcommands.
- Dependencies: uses `CoverageMapping`, `InstrProfReader`, debuginfod/build-ID fetchers, HTTP init, `SpecialCaseList`, thread pool support, coverage exporters, coverage reports, and source views.
- Integration role: parses options, validates mutual exclusions (`-instr-profile` vs `-empty-profile`), loads coverage, optionally remaps source paths, demangles symbol names via an external tool, filters files/functions, and dispatches to `doShow`, `doReport`, or `doExport`.
- Risks and study notes: some errors are fatal exits while others are warnings, so caller behavior is mixed; source file caching is mutex-protected for parallel printing; `addCollectedPath()` treats `FilenameFilters.matchesFilename()` as an exclusion test, so filter semantics are inverted relative to the method name; demangling shells out through temp files, which is robust but expensive and environment-sensitive.
