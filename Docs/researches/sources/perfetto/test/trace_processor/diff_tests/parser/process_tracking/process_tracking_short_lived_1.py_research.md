# Research: sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/process_tracking_short_lived_1.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/process_tracking_short_lived_1.py`
- Purpose: synthetic short-lived child process that exits before `/proc` scraping can provide a true process name.
- Important symbols: `add_newtask`, `add_sched`, `add_process_free`.
- Dependencies/integration: validates tracker fallback to fork-time `new_comm`.
- Risks/study notes: intentionally minimal; useful boundary case for process lifetime shorter than scraper latency.
