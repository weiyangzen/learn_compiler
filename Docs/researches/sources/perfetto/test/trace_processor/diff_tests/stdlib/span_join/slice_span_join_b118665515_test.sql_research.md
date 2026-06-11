# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/slice_span_join_b118665515_test.sql

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/span_join/slice_span_join_b118665515_test.sql`
Purpose: regression SQL for bug `b118665515`, joining `sched` spans against a synthetic time window. Important symbols are `__intrinsic_window(...)`, `span_join(sched PARTITIONED cpu, window_8)`, filtering out idle threads via `thread.is_idle`, and utilization computed as `sum(dur) / cast_double!(10000000)`. Dependencies are built-in `sched`/`thread` tables plus the span-join virtual table implementation. Integration role is to verify span-join correctness on real Android scheduler data and bucketized window slicing. Risks/study notes: hard-coded timestamps/window size make this a narrow regression test, but that is appropriate for bug pinning.
