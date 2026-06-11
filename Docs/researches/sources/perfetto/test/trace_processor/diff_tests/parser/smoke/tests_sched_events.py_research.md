# Research: sources/perfetto/test/trace_processor/diff_tests/parser/smoke/tests_sched_events.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/smoke/tests_sched_events.py`
- Purpose: smoke tests for sched-event parsing from a binary Android trace and a synthetic Python-generated trace.
- Important symbols: `SmokeSchedEvents(TestSuite)` with identical `sched JOIN thread` queries against two sources.
- Dependencies/integration: the synthetic case references `../../common/synth_1.py`, showing the parser accepts generator scripts as trace inputs.
- Risks/study notes: useful baseline for sched row shape and unfinished `dur = -1` handling.
