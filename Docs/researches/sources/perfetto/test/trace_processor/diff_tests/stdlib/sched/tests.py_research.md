# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/sched/tests.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/sched/tests.py`
Purpose: exercises public scheduler stdlib modules such as `sched.thread_level_parallelism`, `sched.time_in_state`, `sched.runnable`, and `sched.latency`. Important symbols are `StdlibSched(TestSuite)`, `INCLUDE PERFETTO MODULE ...`, and table/table-function entrypoints like `sched_runnable_thread_count`, `sched_time_in_state_for_thread_in_interval(...)`, and `sched_latency_for_running_interval`. Dependencies include synthetic traces (`../../common/synth_1.py`) and real fixtures (`example_android_trace_30s.pb`, `android_boot.pftrace`), plus base trace-processor tables like `thread_state`, `thread`, and `sched`. Integration role is to pin module schemas and semantics across both synthetic and real traces, especially joins from derived scheduler views back to canonical tables. Risks/study notes: outputs are fixture-sensitive and often `LIMIT`ed, so they mostly catch contract regressions rather than exhaustively proving correctness over all states.
