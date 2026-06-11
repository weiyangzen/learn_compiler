# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/ftrace_with_tracing_start.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/ftrace_with_tracing_start.py`
Synthetic trace for filtering ftrace data before a `service_event.tracing_started` timestamp. It emits sched switches both before and around `ts=100`; comments document which slices should be dropped and which retained. Dependencies are `synth_common` ftrace/sched helpers. Integration role is validating parser-side session-start filtering. Risk is off-by-one behavior at the exact boundary timestamp.
