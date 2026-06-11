# Research: sources/perfetto/src/trace_processor/metrics/sql/common/clone_duration.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/common/clone_duration.sql`
- Purpose: emits trace cloning/flush latency stats per buffer.
- Important symbols: imports `traced.stats`; `clone_duration_output` packages `traced_clone_flush_latency` rows into `CloneDuration_ByBuffer`.
- Dependencies/integration: pure output formatting over imported traced statistics.
- Risks/study notes: assumes `traced_clone_flush_latency` is present from the module; no local fallback logic.
