# Research: sources/perfetto/src/trace_processor/importers/proto/proto_importer_module.h

Source group: `group-007515-82c9442b31b7`
Grouped report: `Docs/researches/groups/group-007515-82c9442b31b7_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/proto_importer_module.h`
- Purpose: defines the generic module API for proto trace import and the shared module-context object.
- Key symbols: `ModuleResult` tri-state (`Ignored`, `Handled`, `Error`), `ProtoImporterModule` lifecycle hooks (`TokenizePacket`, `ParseTracePacketData`, `ParseTraceConfig`, `OnEventsFullyExtracted`), and `ProtoImporterModuleContext` fields for module registry and sorter streams.
- Dependencies/integration: this is the dispatch contract used by `ProtoTraceReader`/`ProtoTraceParserImpl` and all specialized importer modules.
- Risks/study notes: dispatch semantics are important: once a module returns anything other than `Ignored` during tokenization, later modules are skipped for that packet; `OnEventsFullyExtracted` is phase-3 cleanup/finalization.
