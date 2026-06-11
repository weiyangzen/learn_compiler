# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.SearchUtils/search_benchmark_page.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.SearchUtils/search_benchmark_page.ts`
- Purpose: developer benchmarking page comparing SQL search vs dataset search for a term across multiple iterations, plus result-diff diagnostics.
- Important symbols/config: `BenchmarkRun` stores timing stats and `SearchResultDifference`; `runBenchmark()` captures first-run result sets for semantic comparison while averaging durations across all iterations.
- Dependencies/integration/risks: depends on `executeSqlSearch`, `searchTrackEvents`, `compareSearchResults`, `TrackManagerImpl`, and a non-public `trace.search._providers` access pattern. Risks: intentionally reaches into private-ish `_providers`; benchmark includes app/runtime noise and is not isolated; diff display truncates to first 10 mismatches.
