# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/tests_regression.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/tests_regression.py`
Purpose: regression harness for known span-join bugs and emptiness behavior. Important symbols are `test_android_sched_and_ps_slice_span_join_b118665515` and `test_span_join_unpartitioned_empty`. Dependencies are `android_sched_and_ps.pb`, local SQL regression script `slice_span_join_b118665515_test.sql`, and the diff-test framework. Integration role is bug pinning rather than feature exploration. Risks/study notes: the empty-unpartitioned test asserts that a join with empty left input returns no rows even when right has data, clarifying plain `span_join` semantics versus outer joins.
