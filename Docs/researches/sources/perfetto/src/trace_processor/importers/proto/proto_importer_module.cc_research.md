# Research: sources/perfetto/src/trace_processor/importers/proto/proto_importer_module.cc

Source group: `group-007515-82c9442b31b7`
Grouped report: `Docs/researches/groups/group-007515-82c9442b31b7_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/proto_importer_module.cc`
- Purpose: implements the base module plumbing and generic per-CPU stream push helper.
- Key symbols: template `PushToStream`; default `ProtoImporterModule` virtual method bodies; `RegisterForField`; `ProtoImporterModuleContext::PushFtraceEvent`/`PushEtwEvent`/`PushInlineSchedSwitch`/`PushInlineSchedWaking`.
- Dependencies/integration: bridges modules to `TraceSorter::Stream` instances and grows per-CPU stream vectors lazily via factory callbacks.
- Risks/study notes: `PushToStream` resizes vectors up to `cpu + 1`, so very large sparse CPU ids could allocate many empty slots; base class defaults are intentionally no-op/ignored.
