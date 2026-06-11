# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/tests_outer_join.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/tests_outer_join.py`
Purpose: Python harness for `span_outer_join` scenarios across partitioned, unpartitioned, and mixed modes. Important symbols are `SpanJoinOuterJoin(TestSuite)`, inline empty-side cases, reversed mixed-mode tests, and reuse of `span_outer_join_mixed_test.sql`. Dependencies mirror the left-join harness: diff-test framework, `synth_1.py`, and local SQL/output fixtures. Integration role is broad API-surface coverage for the outer-join virtual table, especially empty-input semantics. Risks/study notes: several tests differ only by which side is empty or partitioned, which is valuable because the operator is not obviously symmetric once `part` columns enter the schema.
