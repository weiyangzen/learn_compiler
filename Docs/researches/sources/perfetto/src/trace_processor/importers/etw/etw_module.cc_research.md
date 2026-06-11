# Research: sources/perfetto/src/trace_processor/importers/etw/etw_module.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etw/etw_module.cc`
Purpose: base ETW importer module stub layered on `ProtoImporterModule`. The default `ParseEtwEventData` is a no-op.
Integration: provides a common type for ETW module variants. Study note: actual functionality is supplied by `EtwModuleImpl`, so this file is mostly scaffolding.
