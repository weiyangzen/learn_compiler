# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/span_outer_join_mixed_test.sql

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/span_outer_join_mixed_test.sql`
Purpose: tests `span_outer_join` between a partitioned left table and an unpartitioned right table. Important symbols are `t1 PARTITIONED part`, plain `t2`, and a dataset with both overlap and non-overlap intervals. Dependencies are the outer-join variant of the span operator and mixed partition handling. Integration role is to verify full outer preservation semantics in asymmetric partition mode. Risks/study notes: because the right side lacks partitions, interpretation of the output `part` column matters; this file helps pin that contract.
