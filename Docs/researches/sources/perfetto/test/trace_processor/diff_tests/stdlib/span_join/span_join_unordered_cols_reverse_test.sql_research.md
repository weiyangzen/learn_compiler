# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/span_join_unordered_cols_reverse_test.sql

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/span_join_unordered_cols_reverse_test.sql`
Purpose: validates that `span_join` does not depend on user column order and works when the partitioned table is passed on the left. Important symbols are `WITHOUT ROWID` tables `t1`/`t2`, deliberately shuffled column layouts, `PRIMARY KEY (part, ts)` on `t2`, and `CREATE VIRTUAL TABLE sp USING span_join(t2 PARTITIONED part, t1)`. Dependencies are the span-join virtual table and SQLite table definitions with timestamp/duration semantics inferred by column names. Integration role is symmetry/regression coverage for schema discovery and join planning. Risks/study notes: because selection is `SELECT ts, dur, part, ...`, correctness depends on the virtual table exposing canonical span columns regardless of source column ordering.
