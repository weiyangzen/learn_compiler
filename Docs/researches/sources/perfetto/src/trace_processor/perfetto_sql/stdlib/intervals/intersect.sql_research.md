# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/intervals/intersect.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/intervals/intersect.sql`
Purpose: generalized interval intersection toolkit.

Important symbols/configuration: helper metasql macros drive interval aggregation and result rebinding. `_interval_intersect` intersects up to 15 tables plus up to 4 partition columns via intrinsic `__intrinsic_interval_intersect`; `_interval_intersect_with_col_names` adapts arbitrary id/ts/dur column names; `_interval_intersect_single` intersects a literal interval with a table; `interval_self_intersect` atomizes a set of overlapping intervals into endpoint-defined segments.

Dependencies: intrinsic interval tree/intersection support; extensive token/metasql machinery.

Integration role: core interval algebra primitive reused across many Linux and export modules.

Risks/study notes: hard limits are encoded directly (15 input tables, 4 agg columns); many helpers assume ordered input; `interval_self_intersect` preserves end markers as zero-duration rows, which downstream code must handle correctly.
