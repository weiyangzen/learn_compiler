# Research: sources/perfetto/src/trace_processor/importers/proto/default_modules.cc

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/default_modules.cc`
Registers the default proto importer module set and captures typed pointers for special modules needing extra entry points (`FtraceModule`, `EtwModule`, `TrackEventModule`). It then appends memory tracker snapshot, Chrome system probes, and minimal metadata modules. Dependencies are module constructors and `ProtoImporterModuleContext`’s ownership vectors/raw pointers. Risk: module registration order can matter for field handling and side effects, but this file does not document ordering constraints beyond the special-pointer setup.
