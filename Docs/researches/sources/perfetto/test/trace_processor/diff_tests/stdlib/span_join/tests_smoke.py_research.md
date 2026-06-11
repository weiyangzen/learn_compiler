# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/tests_smoke.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/tests_smoke.py`
Purpose: smoke/regression coverage for plain `span_join` and unusual-duration handling. Important symbols are the unordered-column tests reusing the two SQL fixtures and `test_span_join_zero_negative_dur`, which points at `span_join_zero_negative_dur_test.sql`. Dependencies are `synth_1.py` or `android_sched_and_ps.pb`, plus inline expected CSVs. Integration role is to keep the basic non-outer span join stable across schema-order and degenerate-duration cases. Risks/study notes: the two unordered-column tests intentionally expect identical output, asserting argument-order symmetry for that dataset.
