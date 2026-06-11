# Research: sources/perfetto/src/trace_processor/plugins/perf_counter/BUILD.gn

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/perf_counter/BUILD.gn`
Build target for perf counter lookup plugin. Links containers/dataframe specs, storage, generated counter/profiler/track tables, SQLite, and plugin infrastructure. Integration role: packages a sample-to-counter-value lookup intrinsic. Study note: this plugin is storage-heavy and table-centric rather than SQL-engine-centric.
