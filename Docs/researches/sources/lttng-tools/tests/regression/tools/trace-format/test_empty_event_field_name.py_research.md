# Research: sources/lttng-tools/tests/regression/tools/trace-format/test_empty_event_field_name.py

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/tools/trace-format/test_empty_event_field_name.py`
- Purpose: validates that a UST event containing an empty field identifier is traceable in both CTF 1.8 and CTF 2.
- Important symbols: `test_event_empty_identifier()` creates a session with configurable `trace_format`, enables `tp:tptest_empty`, regenerates metadata explicitly with `SessionRegenerateTarget.Metadata`, rotates, then counts events.
- Dependencies/integration: uses `lttngtest`, `bt2` is imported but not directly used here, and depends on the test application launched with `emit_event_with_empty_field_name=True`.
- Risks/study notes: the assertion is minimal: only event/discard counts are checked, not field decoding semantics. Metadata regeneration is part of the scenario, so this test also indirectly covers metadata rewrite behavior.
