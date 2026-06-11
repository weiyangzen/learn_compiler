# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/tasks/gpu_tasks.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/tasks/gpu_tasks.sql`
Purpose: extracts raw GPU task slices and computes concurrent task counts over time. Important symbols: `_gpu_tasks` reads `slice` rows from `android_gpu_work_period_track`; `_gpu_active_task_count` uses start/end deltas and a running sum to emit gapless active-task counts where `dur > 0`. Dependencies/integration: this is the base input for GPU attribution and active-region analysis. Risks/study notes: only positive-duration slices are kept; correctness of the concurrency count depends on work-period trace completeness and stable ordering of simultaneous start/end timestamps.
