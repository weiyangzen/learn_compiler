# Research: sources/perfetto/src/trace_processor/importers/etw/etw_tokenizer.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etw/etw_tokenizer.h`
Purpose: declaration of the ETW tokenizer with one public bundle-entry method and a private per-event helper. Integration is narrow: it pushes ETW events into `ProtoImporterModuleContext`.
Study note: this layer preserves the original event blob for the parser rather than decoding fields eagerly.
