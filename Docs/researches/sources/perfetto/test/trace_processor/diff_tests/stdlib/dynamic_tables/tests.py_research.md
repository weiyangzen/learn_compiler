# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/dynamic_tables/tests.py

Source group: `group-007567-7f3c6b260b49`
Grouped report: `Docs/researches/groups/group-007567-7f3c6b260b49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/dynamic_tables/tests.py`
Purpose: regression suite for dynamic tables and utility SQL functions.

- `DynamicTables(TestSuite)` covers ancestor/descendant slice tables, stack-aware slice traversal, flow traversal, annotated perf callstacks, and time-conversion helpers (`ABS_TIME_STR`, `TO_REALTIME`, `TO_MONOTONIC`, `TO_TIMECODE`).
- Several descendant-slice regression tests pin subtle boundary behavior:
  - adjacent stacks at identical timestamps should not cross-connect,
  - instant child slices at a parent/uncle boundary should stay attached to the real parent,
  - parent boundary instants should still count as descendants when `parent_id` confirms it.
- Uses both file-backed fixtures and inline `TextProto` traces with explicit `track_descriptor` and `track_event` begin/end/instant events.
- Integration role: validates core query-time dynamic tables that other modules may rely on for hierarchy and clock conversion.
- Risks: boundary semantics are subtle and parser-dependent; these tests are strong signals for correctness but require careful reading of timestamp inclusivity rules.
- Study note: the regression trio around `descendant_slice` is the most important part of this file for understanding slice hierarchy semantics.
