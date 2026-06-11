# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/timestamps/tests.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/timestamps/tests.py`
Purpose: tests time unit conversion helpers from `time.conversion`. Important symbols are `time_to_ns/us/ms/s/min/hours/days` and inverse `time_from_*` functions, exercised via `VALUES` CTEs against an empty trace. Dependencies are the stdlib module and numeric casting helper `cast_int!`. Integration role is API contract coverage for unit scaling and integer truncation semantics. Risks/study notes: expected outputs show integer division for larger units (`1e14 ns` becomes `1666 min`, `27 h`, `1 day`), so callers should not assume rounding.
