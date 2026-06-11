# Research: sources/lttng-tools/tests/regression/tools/trace-format/test_trace_format_ust.py

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/tools/trace-format/test_trace_format_ust.py`
- Purpose: UST-domain trace-format parity test for local traces plus extra snapshot coverage for both CTF 2 and CTF 1.8.
- Important symbols: `capture_local_ust_trace()` records `tp:tptest` from a launched test app; `test_snapshot_traces()` creates parallel snapshot sessions, validates metadata first-byte differences (`0x1e` for CTF 2), and counts decoded events.
- Dependencies/integration: leans on `trace_format_helpers` for format-comparison and event-count checks; uses `lttngtest.TraceFormat`, snapshot APIs, and `bt2`.
- Risks/study notes: snapshot validation checks trace readability and metadata framing, but not deeper semantic equivalence beyond event counts. It assumes both sessions can trace the same app concurrently without interference.
