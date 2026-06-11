# Research: sources/perfetto/ui/src/core/perf_stats.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/perf_stats.ts`
- Purpose: rolling performance-stat accumulator plus common interface for perf-aware containers.
- Important symbols/config: `PerfStatsContainer`, `PerfStats.addValue`, getters for `mean`, `bufferMean`, `last`, `bufferSize`; `runningStatStr`.
- Dependencies/integration: used by `RafScheduler`, `PerfManager`, and any container exposing perf metrics.
- Risks/study notes: `bufferMean` divides by `buffer.length`; callers should avoid empty-buffer reads if `NaN` is undesirable.
