# Research: sources/perfetto/src/trace_processor/storage/BUILD.gn

Source group: `group-007536-20a13822a9a8`
Grouped report: `Docs/researches/groups/group-007536-20a13822a9a8_research.md`

## `sources/perfetto/src/trace_processor/storage/BUILD.gn`
- Purpose: GN target definition for the `storage` source set.
- Important configuration: target name `storage`, sources `metadata.h`, `stats.h`, `trace_storage.cc`, `trace_storage.h`, and dependencies on shared base, public trace-processor headers, containers, dataframe core, tables, and types.
- Dependencies: GN imports `perfetto.gni`; downstream compilation depends on generated table infrastructure.
- Integration role: packages trace storage core into a reusable build target consumed elsewhere in trace processor.
- Risks: adding storage features usually implies touching deps here when new table/type modules are required; otherwise link/include failures follow.
- Study notes: the target is lean because many table definitions are generated and pulled in transitively from `../tables`.
