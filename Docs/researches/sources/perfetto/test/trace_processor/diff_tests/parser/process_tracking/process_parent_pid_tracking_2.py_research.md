# Research: sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/process_parent_pid_tracking_2.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/process_parent_pid_tracking_2.py`
- Purpose: synthetic trace for the same parent-PID problem, but with thread/process association resolved only after the fork.
- Important symbols: fork event precedes `add_process(10,...)` and `add_thread(11,10,...)`, forcing deferred reconciliation.
- Dependencies/integration: same `synth_common` trace-builder path as the previous file.
- Risks/study notes: exercises out-of-order process-tree vs ftrace ingestion; useful for studying tracker backfilling logic.
