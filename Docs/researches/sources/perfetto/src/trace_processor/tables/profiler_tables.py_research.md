# Research: sources/perfetto/src/trace_processor/tables/profiler_tables.py

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/tables/profiler_tables.py`
Purpose: large schema module for callstack profilers, heap graphs, pprof aggregates, Vulkan allocation logging, GPU metadata, and experimental flamegraph output. Important symbols: stack profile mapping/frame/callsite/sample tables, `PERF_SESSION_TABLE`, `PERF_SAMPLE_TABLE`, `PERF_COUNTER_SET_TABLE`, symbolization via `SYMBOL_TABLE`, heap allocation and ART heap graph tables, and experimental/rendering helpers like `EXPERIMENTAL_FLAMEGRAPH_TABLE`; many tables use `SET_ID`, `DENSE`, self-references, and high-perf SQL access for hot joins. Dependencies: links to `COUNTER_TABLE`, `TRACK_TABLE`, and a dense web of intra-module IDs. Integration role: this is the profiling domain model that other modules extend, including JIT/V8/perf ingestion. Risks/study notes: mixture of mature and experimental/WIP surfaces, several blank docs, explicit TODO about unresolved loop for `classloader_id`, and unsorted heap allocation timestamps are intentional because of importer behavior.
