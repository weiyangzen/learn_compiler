# Research: sources/perfetto/src/trace_processor/plugins/perf_counter/perf_counter.cc

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/perf_counter/perf_counter.cc`
Implements `__intrinsic_perf_counter_for_sample(sample_id, counter_name)`. `PerfCounterExtractor` reuses a generated cursor over `PerfCounterSetTable` filtered by `perf_counter_set_id`; the function validates argument types, resolves `sample_id` into a sample row, obtains `counter_set_id`, interns/looks up the counter name in the string pool, then scans the counter set and returns the matching counter’s `value` by comparing track `name` string IDs directly. Dependencies include `TraceStorage`, generated perf/counter/track tables, `StringPool`, and SQLite bindings. Integration role: bridges sample-centric profiling tables to named performance counters. Risks/study notes: returns only the first matching track name within a counter set; absence of indexing or map structures means per-call scan cost scales with counters in the set.
