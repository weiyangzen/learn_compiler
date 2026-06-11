# Research: sources/perfetto/src/trace_processor/importers/proto/proto_trace_parser_impl.cc

Source group: `group-007515-82c9442b31b7`
Grouped report: `Docs/researches/groups/group-007515-82c9442b31b7_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/proto_trace_parser_impl.cc`
- Purpose: post-sort parser that routes trace packets to modules and handles fallback parsing for Chrome events and Perfetto metatrace.
- Key symbols: `ParseTracePacket` scans `modules_by_field` in field-number order and returns after the first matching field’s modules run; `ParseTrackEvent`, `ParseEtwEvent`, `ParseFtraceEvent`, `ParseInlineSchedSwitch`, `ParseInlineSchedWaking`; `ParseChromeEvents`; `ParseMetatraceEvent`; `GetMetatraceInternedString`.
- Dependencies/integration: central dispatcher over `ProtoImporterModuleContext`; fallback logic writes into `chrome_raw`, metadata, slice, counter, arg, and track tables using `ArgsTracker`, `MetadataTracker`, `TrackTracker`, `SliceTracker`, `EventTracker`, and `ProcessTracker`.
- Risks: `ParseTracePacket` returns after handling the first registered field, so multi-feature packets depend on module registration/field layout choices; Chrome metadata names are untrusted and copied into heap strings for safety; metatrace arg-array handling relies on stable sort and synthesized keys.
- Study notes: understand this file as the phase-2 orchestration point after tokenization/sorting; module-based parsing takes precedence over the built-in Chrome/metatrace fallbacks.
