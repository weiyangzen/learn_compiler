# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/span_join_unordered_cols_test.sql

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/span_join_unordered_cols_test.sql`
Purpose: same unordered-column coverage as the reverse variant, but with `t1` on the left and partitioned `t2` on the right. Important symbols mirror the reverse test, with `CREATE VIRTUAL TABLE sp USING span_join(t1, t2 PARTITIONED part)`. Dependencies and integration role are the same: verifying column-order independence and left/right argument handling. Risks/study notes: together with the reverse test, this file establishes that partition metadata and span splitting should be orthogonal to physical column order.
