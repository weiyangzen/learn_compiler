# Research: sources/perfetto/test/trace_processor/diff_tests/tables/tests.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/tables/tests.py`
Purpose: broad table-level trace processor regression suite across null handling, thread/process metadata, stats/metadata virtual tables, machine-aware schemas, flow directionality, time conversion, and a few stdlib modules. Important symbols include `Tables(TestSuite)`, `TraceInjector` for injecting `machine_id`, `Metric('trace_metadata')`, helpers like `extract_metadata*`, and modules `sched.thread_state_flattened`, `sched.thread_executing_span`, and `android.user_list`. Dependencies are diff-test harness classes plus fixture traces such as `android_monitor_contention_trace.atr`, `ftrace_error_stats.pftrace`, and textproto traces. Integration role: verifies exported tables (`thread`, `cpu_track`, `metadata`, `stats`, `flow`, `machine`) behave correctly in single- and multi-machine sessions and that helper SQL APIs expose the right identity columns. Risks: many tests lock exact schema rows and numeric ids; multi-machine semantics are subtle, so changes in normalization or default ids can cause broad fallout. Study by tracking which tests validate table contents versus schema columns versus helper functions.
