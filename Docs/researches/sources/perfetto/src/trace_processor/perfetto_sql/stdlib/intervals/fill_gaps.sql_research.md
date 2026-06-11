# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/intervals/fill_gaps.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/intervals/fill_gaps.sql`
Purpose: fills uncovered time gaps so every group has contiguous coverage from `trace_start()` to `trace_end()`.

Important symbols/configuration: `_intervals_fill_gaps(group_cols, data_cols, data)` uses metasql unparenthesizing and unions source rows with leading, trailing, missing-group, empty-input, and between-slice gap rows, populating `data_cols` with NULL via `__ifg_null`.

Dependencies: `std.metasql.unparenthesize`, trace boundary functions, ordered non-overlapping source intervals per group.

Integration role: normalization helper for time-series/state tables.

Risks/study notes: assumes no overlaps within a group; grouping with `(NULL)` is supported but means window partitioning/grouping on null expressions; final `ORDER BY ts` ignores grouping, so consumers needing per-group order must re-sort.
