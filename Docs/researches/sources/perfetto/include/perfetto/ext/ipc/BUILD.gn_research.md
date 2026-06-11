# Research: sources/perfetto/include/perfetto/ext/ipc/BUILD.gn

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/ipc/BUILD.gn`
Purpose: GN target for the public IPC header surface. Important configuration: source set `ipc` publicly depends on `protozero` and `../base`, and exports client/host/service/codegen-related headers. Integration role: packages Perfetto’s typed IPC layer as a separate extension module. Study note: the listed headers show both runtime primitives and codegen support are part of the public surface.
