# Research: sources/perfetto/src/trace_processor/tables/BUILD.gn

Source group: `group-007536-20a13822a9a8`
Grouped report: `Docs/researches/groups/group-007536-20a13822a9a8_research.md`

## `sources/perfetto/src/trace_processor/tables/BUILD.gn`
- Purpose: GN build definition for generated trace-processor table code and the thin `tables` source set.
- Important configuration: source set `tables` includes `macros_internal.h`, depends on default deps and dataframe core, and publicly depends on generated target `:tables_python`. `perfetto_tp_tables("tables_python")` generates code/docs from multiple `*_tables.py` schema sources.
- Dependencies: `perfetto_tp_tables.gni`, `test.gni`, and the listed Python table schema inputs.
- Integration role: this is the generation entry point for the table types consumed heavily by `TraceStorage`.
- Risks: generated code shape/order is upstream of storage layout assumptions. Any schema-file reordering or generator behavior change can ripple into `tables::AllTables`, `kTableCount`, and dataframe initialization.
- Study notes: despite the target name, `tables_python` is not runtime Python; it is build-time schema generation feeding C++ table definitions and docs.
