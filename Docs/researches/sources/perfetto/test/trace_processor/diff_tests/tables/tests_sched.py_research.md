# Research: sources/perfetto/test/trace_processor/diff_tests/tables/tests_sched.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/tables/tests_sched.py`
Purpose: scheduling/ftrace regression suite focused on `sched`, `thread_state`, wakeup graph modules, CPU tables, and machine-aware raw event plumbing. Important symbols are `TablesSched(TestSuite)`, imported modules `sched.thread_executing_span`, `sched.thread_executing_span_with_slice`, `sched.with_context`, and `BinaryProto(..., PrintProfileProto)` for validating pprof output. Dependencies include multiple trace fixtures plus `TraceInjector` for machine-id variants. Integration role: this is the main SQL-level contract suite for scheduler-derived tables, critical-path analysis macros/table functions, wakeup graph structure, and ftrace common flags. Risks: many expectations depend on exact timestamps/ids from fixture traces; the graph and profile tests are especially brittle if internal wakeup-graph construction changes.
