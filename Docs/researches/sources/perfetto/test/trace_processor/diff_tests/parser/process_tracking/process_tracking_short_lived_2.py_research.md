# Research: sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/process_tracking_short_lived_2.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/process_tracking_short_lived_2.py`
- Purpose: short-lived child that renames before disappearing, simulating exec-like renaming without later process scrape.
- Important symbols: same as short-lived_1 plus `add_rename(... new_comm='true_name')`.
- Dependencies/integration: checks rename wins over initial fork name for final thread/process naming.
- Risks/study notes: no `process_free`; test focuses on rename precedence rather than cleanup.
