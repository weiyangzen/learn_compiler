# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/span_join_zero_negative_dur_test.sql

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/span_join_zero_negative_dur_test.sql`
Purpose: exercises `span_outer_join` behavior when inputs contain zero and negative durations. Important symbols are `PRIMARY KEY (part, ts, dur)` to allow duplicate timestamps with unusual durations, mixed rows like `(1, 0, 0)` and `(5, -1, 0)`, and `SELECT ts, dur, part FROM sp`. Dependencies are the outer-span-join virtual table and its interpretation of degenerate spans. Integration role is regression coverage for nonstandard duration handling, especially because negative duration is often used in Perfetto for “open-ended” intervals. Risks/study notes: expected duplicates in output imply the operator preserves pathological rows rather than normalizing them away.
