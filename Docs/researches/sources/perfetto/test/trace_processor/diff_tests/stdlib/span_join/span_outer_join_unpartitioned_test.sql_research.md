# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/span_outer_join_unpartitioned_test.sql

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/span_outer_join_unpartitioned_test.sql`
Purpose: unpartitioned full outer span join smoke test. Important symbols are simple `t1`/`t2` tables, a few overlapping rows, and `CREATE VIRTUAL TABLE sp USING span_outer_join(t1, t2)`. Dependencies are the basic outer-join implementation without partition logic. Integration role is to cover the simplest API surface before layered partition variants. Risks/study notes: no comments describe precise split expectations, so the `.out` file referenced by callers is the real executable spec.
