# Research: sources/perfetto/src/trace_processor/importers/common/global_stats_tracker.h

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/global_stats_tracker.h`
Purpose: declaration and rationale for the global stats facade.

Important symbols/configuration:
- Public APIs cover scoped set/get/increment for single and indexed stats, plus convenience wrappers for global-scope stats.
- `TraceExecutionTimeIntoStats` returns an RAII scope-exit helper that records wall time into a global stat.
- Large comment on `ZeroSingleStatsForContext` explains backward-compatibility requirements with legacy stats exposure in SQL and JSON.

Dependencies/integration:
- Uses `StatsTable`, `storage/stats.h`, and `base::OnScopeExit`/wall-time helpers.

Risks/study notes:
- The comment block is important design documentation: removing eager zeroing would break query/export contracts.
- Side index keys include context and optional index, so row identity is precise but tightly coupled to `stats.h` declarations.
