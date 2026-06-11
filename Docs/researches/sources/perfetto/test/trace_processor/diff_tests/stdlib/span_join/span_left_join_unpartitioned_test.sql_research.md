# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/span_left_join_unpartitioned_test.sql

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/span_left_join_unpartitioned_test.sql`
Purpose: minimal unpartitioned `span_left_join` behavior with three overlap patterns. Important symbols are `t1`, `t2`, and comments describing split, fully-covered, and bridging-right rows. Dependencies are the unpartitioned left-join virtual table path. Integration role is a compact sanity case for left-preserving splitting without partition complexity. Risks/study notes: it omits empty-side and degenerate-duration cases, which are covered elsewhere.
