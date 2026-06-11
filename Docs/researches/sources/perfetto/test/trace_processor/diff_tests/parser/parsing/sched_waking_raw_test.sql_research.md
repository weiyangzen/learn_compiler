# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/sched_waking_raw_test.sql

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/sched_waking_raw_test.sql`
Query over raw `ftrace_event` plus `args` for `sched_waking`. It returns timestamp, event name, cpu, and typed/string args ordered by cpu/time. Integration role is validating raw-table ingestion for compact sched traces, separate from higher-level `thread_state` materialization. Risk is low; it is a direct inspection query.
