# Research: sources/perfetto/test/trace_processor/PRESUBMIT.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/PRESUBMIT.py`
- Purpose: presubmit check enforcing SQL test naming under `trace_processor`.
- Important symbols: `RunAndReportIfLong`, `CheckChange`, `CheckSqlTest`. It flags any changed `*.sql` file not ending in `_test.sql`.
- Dependencies/integration: standard depot_tools-style `input_api`/`output_api` hook, `USE_PYTHON3 = True`.
- Risks/study notes: file naming is the only enforced policy visible here; it skips already-suffixed `_test.sql` and prints timing only for slow checks.
