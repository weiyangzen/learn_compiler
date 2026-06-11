# Research: sources/perfetto/protos/perfetto/trace/perfetto/perfetto_metatrace.proto

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/perfetto/perfetto_metatrace.proto`
Schema for tracing Perfetto’s own execution. `PerfettoMetatrace` records either event ids/names or counters, per-thread context, overruns, free-form args, and inline interned strings. Integration role is self-profiling/debugging; risk is mixed id-based and name-based encodings that consumers must handle correctly.
