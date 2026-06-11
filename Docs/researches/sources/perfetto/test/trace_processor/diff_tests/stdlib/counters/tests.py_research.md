# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/counters/tests.py

Source group: `group-007567-7f3c6b260b49`
Grouped report: `Docs/researches/groups/group-007567-7f3c6b260b49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/counters/tests.py`
Purpose: tests for generic counter-interval helper logic.

- `StdlibCounterIntervals(TestSuite)` validates `counters.intervals`, specifically `counter_leading_intervals!(data)`.
- Uses inline SQL `VALUES` tables to test interval generation, `dur`, `next_value`, and `delta_value` behavior across multiple tracks and repeated values.
- `test_intervals_counter_leading_zero_deltas` is an edge-case regression around collapsing or preserving zero-delta segments.
- Dependencies: one dummy trace file establishes a timeline ceiling; logic is mostly pure SQL.
- Integration role: verifies reusable intervalization macros used by higher-level modules.
- Risks: the terminal interval duration depends on trace end, so any harness-level change to synthetic-trace span could affect expected long tail durations.
- Study note: useful minimal reference for how Perfetto counter interval macros treat equal consecutive values.
