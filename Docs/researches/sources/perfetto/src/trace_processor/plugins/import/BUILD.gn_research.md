# Research: sources/perfetto/src/trace_processor/plugins/import/BUILD.gn

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/import/BUILD.gn`
Build definition for the `import` plugin. It compiles `import.cc/.h` and links SQLite, basic trace-processor types, base/plugin infrastructure, Perfetto SQL engine, and SQLite helpers. Integration role: very small plugin wrapping module import into a function. Study note: no storage/types dependency because behavior is connection-driven only.
