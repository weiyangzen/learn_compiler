# Research: sources/lttng-modules/include/instrumentation/events/lttng-test.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/lttng-test.h`
- Purpose: Test-only tracepoints used to exercise LTTng filtering, enum metadata, sequences/arrays/bitfields, and recursion handling.
- Important symbols/configuration: Defines `trace_test_event`, inline helper `__trace_count`, enums `lttng_test_filter_event_enum` and `lttng_test_filter_event_multi_range_enum`, plus events `lttng_test_filter_event` and `lttng_test_recursive_event`.
- Dependencies/integration: Mostly self-contained; the recursive test intentionally calls `trace_test_event()` from a field expression through `__trace_count`.
- Risks/study notes: Valuable for studying metadata generation edge cases; the recursive event is intentionally unusual and should not be read as normal production tracing style.
