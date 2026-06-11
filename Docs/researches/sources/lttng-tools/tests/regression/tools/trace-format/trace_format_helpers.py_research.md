# Research: sources/lttng-tools/tests/regression/tools/trace-format/trace_format_helpers.py

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/tools/trace-format/trace_format_helpers.py`
- Purpose: shared utilities for trace-format tests: metadata discovery, CTF 2 metadata smoke checks, Babeltrace text conversions, output canonicalization, event counting, and full cross-format comparison orchestration.
- Important symbols: `compare_text_files()` provides line-by-line diagnostics; `get_metadata_directory()` finds the first `metadata` file in a trace tree; `censor_section*()` removes host/format-specific noise; `test_local_trace_all_formats()` is the top-level harness.
- Dependencies/integration: uses `bt2` plugins and `QueryExecutor`, `babeltrace2` CLI sinks (`sink.text.pretty`, `sink.text.details`), regex-based output normalization, and `lttngtest` TAP cases.
- Risks/study notes: text comparisons depend on aggressive censoring to absorb machine differences, so studying `censor_section_lines()` is key to understanding what trace differences are considered acceptable. `check_trace_event_counts()` uses private `bt2._EventMessageConst`, which is stable enough in tests but not public API style.
