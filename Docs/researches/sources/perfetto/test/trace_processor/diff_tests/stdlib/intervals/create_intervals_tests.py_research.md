# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/intervals/create_intervals_tests.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/intervals/create_intervals_tests.py`
- Purpose/integration: validates `intervals.create_intervals` through `_interval_create!(starts, ends)` using synthetic start/end timestamp sets; covers sorted/unsorted input, repeated end reuse, partial matches, empty starts, and equal timestamps.
- Risks/study notes: outputs show important semantics: unmatched starts are dropped, inputs need not be pre-sorted, and ends are not consumed globally; the equal-start/end test implies matching uses a later compatible end, not the same timestamp.
