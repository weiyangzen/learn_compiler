# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/span_left_join_left_unpartitioned_test.sql

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/span_left_join_left_unpartitioned_test.sql`
Purpose: tests the opposite mixed mode: unpartitioned left input and partitioned right input. Important symbols are a dense set of commented inserts covering before/inside/bridging/missing cases across partitions `0..6`, and `CREATE VIRTUAL TABLE sp USING span_left_join(t1, t2 PARTITIONED part)`. Dependencies are the left-join virtual table and its handling of right partitions when the left side has none. Integration role is broad scenario coverage for span splitting and null-extension under asymmetric partitioning. Risks/study notes: this is one of the richer behavioral specs in the span-join subset because comments map each inserted row to an intended overlap case.
