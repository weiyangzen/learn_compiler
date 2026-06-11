# Research: sources/perfetto/src/trace_processor/trace_processor_storage_impl.cc

Source group: `group-007538-cc9150536e7f`
Grouped report: `Docs/researches/groups/group-007538-cc9150536e7f_research.md`

## `sources/perfetto/src/trace_processor/trace_processor_storage_impl.cc`
- Purpose: parsing/storage pipeline implementation without the SQL/plugin shell layer. It manages parser creation, incremental parsing, sorter flushing, EOF finalization, trace hashing, and parser-context destruction.
- Important symbols: constructor reader registration, `Parse`, `Flush`, `NotifyEndOfFile`, `OnPushDataToSorter`, `OnEventsFullyExtracted`, `DestroyContext`.
- Dependencies: `ForwardingTraceParser`, `TraceProcessorContext`, `ProtoTraceReader`, many trackers (`symbol_tracker`, `process_tracker`, `slice_tracker`, etc.), `PacketAnalyzer`, descriptor pool loading from `cfg.extra_parsing_descriptors`.
- Integration role: base class for `TraceProcessorImpl`; provides the shared parse/finalization lifecycle used by both storage-only and full queryable TP paths.
- Risks: comments explicitly warn not to add logic to `Flush`/`NotifyEndOfFile` because `TraceProcessorImpl::NotifyEndOfFile` reorders the stages manually. Error handling is deliberately “unrecoverable” after a parse failure. Hash-derived UUID metadata is only based on the first 4096 bytes unless a UUID is found in-trace.
