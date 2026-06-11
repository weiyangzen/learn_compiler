# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/thread_counter_and_track_test.sql

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/thread_counter_and_track_test.sql`
Simple helper query selecting timestamp, thread-counter-track name, value, and tid. It joins `counter`, `thread_counter_track`, and `thread`. Integration role is generic validation of thread-scoped counters and naming. Risk is negligible.
