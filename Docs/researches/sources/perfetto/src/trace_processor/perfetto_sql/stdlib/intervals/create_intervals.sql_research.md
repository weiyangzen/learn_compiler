# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/intervals/create_intervals.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/intervals/create_intervals.sql`
Purpose: creates intervals by matching each start timestamp with the next strictly greater end timestamp.

Important symbols/configuration: `_interval_create(starts_table, ends_table)` sorts both sides, aggregates timestamps into intrinsic sets, and calls `__intrinsic_interval_create`; output is `(ts, dur)`.

Dependencies: intrinsic `__intrinsic_interval_create`; input tables need only `ts`.

Integration role: efficient primitive for event-pairing patterns.

Risks/study notes: semantics are strictly “next greater end,” so equal timestamps are not matched; unmatched starts are simply omitted by intrinsic behavior implied here.
