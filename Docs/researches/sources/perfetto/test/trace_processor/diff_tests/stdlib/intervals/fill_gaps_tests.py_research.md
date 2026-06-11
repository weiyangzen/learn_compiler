# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/intervals/fill_gaps_tests.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/intervals/fill_gaps_tests.py`
- Purpose/integration: exercises `intervals.fill_gaps` via `_intervals_fill_gaps!((group_cols), (value_cols), table)` using synthetic trace bounds from `make_trace_bounds`; verifies gap filling across trace start/end, per-group partitioning, multi-column groups, and NULL-filled filler rows.
- Risks/study notes: this file pins subtle behavior around empty input and “group exists but interval data is NULL” cases; the `union_guarantees_group` case shows the macro treats group identity separately from interval validity.
