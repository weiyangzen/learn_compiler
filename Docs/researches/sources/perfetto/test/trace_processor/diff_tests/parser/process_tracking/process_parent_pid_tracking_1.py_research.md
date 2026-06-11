# Research: sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/process_parent_pid_tracking_1.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/process_parent_pid_tracking_1.py`
- Purpose: synthetic trace generator for parent-PID tracking when a worker thread’s TGID is known before fork.
- Important symbols: `synth_common.create_trace()`, `add_process`, `add_thread`, `add_newtask`; child process `20` is forked from thread `11` with `flags=0`.
- Dependencies/integration: emits serialized proto to stdout for `Path(...)`-based parser tests.
- Risks/study notes: imports `CLONE_THREAD` but does not use it; scenario is specifically “fork from non-main thread with prior process-tree knowledge”.
