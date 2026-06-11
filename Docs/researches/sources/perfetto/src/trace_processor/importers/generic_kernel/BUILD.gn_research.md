# Research: sources/perfetto/src/trace_processor/importers/generic_kernel/BUILD.gn

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/generic_kernel/BUILD.gn`
- Purpose: build definition for generic-kernel proto importer module.
- Important symbols/configuration: `source_set("full")` with module/parser headers and sources.
- Dependencies: protozero-generated `generic_kernel`/common/trace protos, storage/types/common importer layers, proto importer module base.
- Integration role: compiles the module that plugs generic-kernel packet fields into the proto importer pipeline.
- Risks: none visible beyond standard dependency tight-coupling to generated proto field sets.
