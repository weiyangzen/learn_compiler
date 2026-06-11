# Research: sources/perfetto/src/trace_processor/importers/proto/default_modules.h

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/default_modules.h`
Simple declaration of `RegisterDefaultModules`. Its integration role is the central entry point for constructing the baseline proto importer graph. No configuration is exposed here; all policy lives in the `.cc`. Study note: the forward-declared `ProtoImporterModuleContext` implies consumers need only the registration function, not module internals.
