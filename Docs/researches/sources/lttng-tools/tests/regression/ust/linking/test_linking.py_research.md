# Research: sources/lttng-tools/tests/regression/ust/linking/test_linking.py

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/linking/test_linking.py`
- Purpose: checks that different linkage strategies produce the expected number of events and correct payload content.
- Important symbols: `validate_event()`, `validate_event_payload_field()`, and `validate_demo2_event()` verify both names and field values; runtime test list includes static, built-in, and optionally preload/shared cases.
- Dependencies/integration: depends on local binaries, `bt2` event iteration, and on the absence of events from bare `demo` when shared providers are not preloaded.
- Risks/study notes: validation is strict about event ordering and stringified payload representations. It also treats any exception during trace reading as diagnostic only, so the final count assertion carries most of the verdict.
