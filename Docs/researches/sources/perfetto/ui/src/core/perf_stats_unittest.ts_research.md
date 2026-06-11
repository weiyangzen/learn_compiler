# Research: sources/perfetto/ui/src/core/perf_stats_unittest.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/perf_stats_unittest.ts`
- Purpose: verifies `PerfStats` buffer size and moving-average behavior.
- Important symbols/config: tests before and after ring-buffer saturation.
- Dependencies/integration: covers only numeric accumulation logic.
- Risks/study notes: no coverage for `runningStatStr()` or empty-buffer behavior.
