# Research: sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/tests.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/tests.py`
- Purpose: comprehensive parser-level validation of process/thread tracking, naming, parentage, machine IDs, runtime counters, idle-thread detection, kthread metadata, and related regressions.
- Important symbols: `ProcessTracking(TestSuite)`, `TraceInjector` for `machine_id`, inline `TextProto` traces, and many SQL checks over `thread`, `process`, `sched`, `counter`, `stats`, and arg extraction.
- Dependencies/integration: consumes all local synthetic generators plus fixture traces like `compact_sched.pb`, `arcvm_trace.pb.gz`, and `track_event_process_rename.pftrace`.
- Risks/study notes: broad contract surface; important invariants include multiple rows per reused TID, `parent_upid` resolution from non-main threads, `is_idle == pid=0`, explicit handling of `process_start_from_boot`, and `cmdline_is_comm` effects on main-thread naming.
