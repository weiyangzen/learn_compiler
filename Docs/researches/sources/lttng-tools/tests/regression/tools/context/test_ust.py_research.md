# Research: sources/lttng-tools/tests/regression/tools/context/test_ust.py

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/context/test_ust.py`
- Purpose: validates that selected UST common-context fields exist in produced traces and carry expected values.
- Important symbols: `context_trace_field_name()`, `trace_stream_class_has_context_field_in_event_context()`, `trace_events_have_context_value()`, and `test_static_context()`.
- Dependencies: `bt2` for trace inspection, `lttngtest` context/event-rule classes, and the wait-trace test application.
- Integration role: bridges session configuration (`channel.add_context`) to actual CTF event common context in the recorded trace.
- Risks: `assert len(trace_class)` only checks non-empty, not “exactly one stream class” as the comment claims; Java application context is only validated against `{}` and not a richer value; top-level script structure means import executes tests immediately.
- Study note: this file is a good map of how the test harness exposes UST context types.
