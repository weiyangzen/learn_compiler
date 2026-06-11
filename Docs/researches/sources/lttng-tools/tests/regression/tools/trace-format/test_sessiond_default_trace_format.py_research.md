# Research: sources/lttng-tools/tests/regression/tools/trace-format/test_sessiond_default_trace_format.py

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/tools/trace-format/test_sessiond_default_trace_format.py`
- Purpose: verifies session daemon default trace-format selection via CLI option and environment variable, plus explicit session-level override precedence.
- Important symbols: `_is_ctf2_trace()` inspects the metadata preamble version via `extract_prop()`; `_capture_trace()` is a reusable local UST capture helper; the four `_test_*` functions each open their own test environment with different `sessiond` settings.
- Dependencies/integration: uses `bt2`, `extract_ctf_2_prop.extract_prop`, and `trace_format_helpers.get_metadata_directory`; `sessiond_extra_args` and `extra_env_vars` are passed through `lttngtest.test_environment()`.
- Risks/study notes: detection is metadata-format-based, not event-content-based. The file depends on Babeltrace >= 2.1 and on JSON parseability of extracted CTF 2 metadata; malformed metadata falls back to “not CTF 2”.
