# Research: sources/perfetto/src/trace_processor/importers/etw/etw_module_impl.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etw/etw_module_impl.h`
Purpose: declaration of the full ETW module implementation, bundling `EtwTokenizer` and `EtwParser`. Its override of `ParseEtwEventData` runs the parser and logs parser errors.
Integration: connects tokenization-time ETW event extraction to parse-time ingestion. Study note: parse failures are logged, not escalated, so malformed ETW events are non-fatal at this layer.
