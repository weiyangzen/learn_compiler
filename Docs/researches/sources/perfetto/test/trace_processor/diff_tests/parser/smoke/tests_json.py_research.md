# Research: sources/perfetto/test/trace_processor/diff_tests/parser/smoke/tests_json.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/smoke/tests_json.py`
- Purpose: JSON trace parser smoke tests.
- Important symbols: one sched query and one slice-depth histogram on `sfgate.json`.
- Dependencies/integration: validates JSON import into standard `sched`, `slice`, and `track` tables.
- Risks/study notes: first test expects no sched rows, so success here includes “cleanly parse a trace without sched output”.
