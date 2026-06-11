# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/counters/intervals.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/counters/intervals.sql`
Purpose: generic “counter to intervals” macro.

Important symbols/configuration: `counter_leading_intervals(counter_table)` calls C++ intrinsic `__intrinsic_counter_intervals("leading", trace_end(), ...)` after aggregating per-track rows with `__intrinsic_counter_per_track_agg`; returns `id/ts/dur/track_id/value/next_value/delta_value`.

Dependencies: Perfetto intrinsics and a counter-like input schema with `id, ts, track_id, value`.

Integration role: core primitive reused by CPU frequency/idle and memory high-watermark modules.

Risks/study notes: relies on stable per-track ordering by `ts`; final interval extends to `trace_end()`, which is correct for trace-wide summaries but may surprise local-window consumers.
