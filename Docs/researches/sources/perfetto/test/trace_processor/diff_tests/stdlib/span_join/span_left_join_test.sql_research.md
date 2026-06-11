# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/span_left_join_test.sql

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/span_left_join_test.sql`
Purpose: canonical partitioned-vs-partitioned `span_left_join` scenario. Important symbols are partitioned `t1` and `t2`, inserted rows that force splitting, complete coverage, bridging gaps, and unmatched partitions, and final `SELECT * FROM sp`. Dependencies are the span-left-join virtual table and partition-aware interval algebra. Integration role is the main golden scenario for preserved-left semantics in the span stdlib. Risks/study notes: because both sides are partitioned, this file is a good reference for the intended semantics before reading the mixed/unpartitioned variants.
