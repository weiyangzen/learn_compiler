# Research: sources/perfetto/src/trace_processor/plugins/stack_functions/BUILD.gn

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/stack_functions/BUILD.gn`
Build definition for stack manipulation functions. Links protozero, stack proto definitions, storage/generated profiler tables, SQLite, and plugin infrastructure. Integration role: packages SQL helpers that construct serialized `Stack` blobs. Study note: unlike pprof functions, this target produces stack-blob building blocks, not final profile exports.
