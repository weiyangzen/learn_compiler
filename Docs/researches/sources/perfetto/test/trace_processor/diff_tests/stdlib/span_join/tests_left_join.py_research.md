# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/tests_left_join.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/tests_left_join.py`
Purpose: Python harness binding the various `span_left_join*.sql` files and a few inline edge cases into named diff tests. Important symbols are `SpanJoinLeftJoin(TestSuite)`, `Path('...sql')`/`Path('...out')`, and inline tests for empty right input and mismatched partition values. Dependencies are the diff-test framework, synthetic trace `../../common/synth_1.py`, and the SQL fixture files in the same directory. Integration role is test registration and golden-output wiring rather than SQL logic itself. Risks/study notes: the trace fixture is incidental here because these SQL tests mostly create their own tables.
