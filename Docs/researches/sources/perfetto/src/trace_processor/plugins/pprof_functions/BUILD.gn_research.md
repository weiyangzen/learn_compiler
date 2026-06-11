# Research: sources/perfetto/src/trace_processor/plugins/pprof_functions/BUILD.gn

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/pprof_functions/BUILD.gn`
Build file for pprof/profile-building aggregate functions. Links SQLite, trace-processor basic types, protobuf zero-copy types, storage/types, and `util:profile_builder`. Integration role: packages profile proto generation from SQL aggregation. Study note: dependency on `profile_builder` is the real functional core; plugin just adapts SQL rows into it.
