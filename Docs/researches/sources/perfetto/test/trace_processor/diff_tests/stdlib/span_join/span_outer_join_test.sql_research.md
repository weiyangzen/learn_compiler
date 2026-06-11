# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/span_outer_join_test.sql

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/span_outer_join_test.sql`
Purpose: canonical partitioned full outer span join. Important symbols mirror `span_left_join_test.sql` but use `span_outer_join`, so unmatched intervals from either side must appear. Dependencies are the outer-join virtual table and partition-aware interval splitting. Integration role is the primary behavioral spec for full outer semantics in the stdlib. Risks/study notes: comments again act as scenario documentation and should be used when reasoning about expected output shape.
