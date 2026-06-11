# Research: sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/process_tracking_exec.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/process_tracking_exec.py`
- Purpose: synthetic fork-then-exec style lifecycle test.
- Important symbols: parent `10`, child `11`, `add_newtask`, `add_sched`, process scrape packets, `add_rename(... new_comm='true_name')`, later process scrape with `true_process_name`.
- Dependencies/integration: combines scheduler, task creation, rename, and proc-scrape sources to test final process/thread naming.
- Risks/study notes: separates thread rename from process scrape rename; expected end state distinguishes process name (`true_process_name`) from thread name (`true_name`).
