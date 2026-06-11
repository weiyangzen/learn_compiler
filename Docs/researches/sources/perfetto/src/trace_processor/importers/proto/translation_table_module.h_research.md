# Research: sources/perfetto/src/trace_processor/importers/proto/translation_table_module.h

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/translation_table_module.h`
Purpose: declares the translation-table importer module. It stores only a `TraceProcessorContext*` and private parse helpers for each translation-table subtype.

Dependencies: protozero field access, packet-sequence state, `ProtoImporterModule`, and full `TraceProcessorContext`. Study note: this module is intentionally narrow; all persistence lives in translation-table services on the context.
