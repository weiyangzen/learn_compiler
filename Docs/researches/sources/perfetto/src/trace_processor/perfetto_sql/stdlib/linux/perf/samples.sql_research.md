# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/perf/samples.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/perf/samples.sql`
Purpose: summarize perf sample callstacks.

Important symbols/configuration: includes `callstacks.stack_profile`; `_linux_perf_raw_callstacks` expands all `perf_sample.callsite_id` through `_callstacks_for_callsites!`; index on `parent_id` supports later traversal; `linux_perf_samples_summary_tree` joins cumulative counts from `_callstacks_self_to_cumulative!`.

Dependencies: perf samples, callstack helper module, index creation.

Integration role: produces a flamegraph/tree-style summary for perf sampling data.

Risks/study notes: raw callstack table materialization and indexing imply potentially large memory footprint; summary counts are sample counts, not time.
