# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/span_left_join_left_partitioned_test.sql

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/span_left_join_left_partitioned_test.sql`
Purpose: tests `span_left_join` where the left input is partitioned and the right input is unpartitioned. Important symbols are `t1 PARTITIONED part`, unpartitioned `t2`, and a dataset arranged so some left partitions match while others do not. Dependencies are the span-left-join virtual table and span splitting logic across mixed partitioning modes. Integration role is to confirm that partitioning on the preserved side does not leak unmatched right spans into unrelated partitions. Risks/study notes: comments encode scenario intent and are more informative than raw data values; unmatched left rows must survive because this is a left join.
