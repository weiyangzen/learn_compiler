# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/thread_executing_span.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/thread_executing_span.sql`
- Purpose: build wakeup/execution-span graph and critical-path machinery. Important symbols: `_runnable_state`, `_is_fuchsia`, `_is_runnable_state` macro, `_wakeup`, `_wakeup_map`, `_wakeup_graph`, `_intervals_to_roots`, `_critical_path_*`, `_thread_executing_span_critical_path`; deps include `intervals.overlap`, `intervals.intersect`, `metadata`, intrinsic critical-path walkers. Integration: central advanced scheduler-causality engine. Risks/study notes: heavy/complex; older Android traces lack reliable IRQ context; many steps assume finite durations and consistent state transitions.
