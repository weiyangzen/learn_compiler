# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/traced/stats.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/traced/stats.sql`
- Purpose: derive clone/flush latency metrics from `stats`. Symbols: `traced_clone_flush_latency` and `traced_trigger_clone_flush_latency`, keyed by `(buffer_id, machine_id, trace_id)` and computed from timestamp stat differences. Integration: trace-daemon operational diagnostics. Risks: depends on exact stat names and nonzero trigger/start timestamps; null-safe joining uses `IS` semantics for scoped nulls.
