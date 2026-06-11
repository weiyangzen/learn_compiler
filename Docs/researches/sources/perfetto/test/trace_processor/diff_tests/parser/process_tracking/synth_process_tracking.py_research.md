# Research: sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/synth_process_tracking.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/synth_process_tracking.py`
- Purpose: main synthetic trace for complex process/thread tracking scenarios.
- Important symbols: repeated `add_sched`, `add_newtask`, `add_process`, `add_thread`; covers missing proc entries, late-created threads, nested thread spawning, process fork without `CLONE_THREAD`, and TID recycling.
- Dependencies/integration: drives most assertions in `process_tracking/tests.py`.
- Risks/study notes: best single study artifact for tracker semantics; comments describe intended SQL-visible outcomes, including unjoinable threads and fresh UTIDs for recycled TIDs.
