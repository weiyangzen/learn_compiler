# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_module.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_module.cc`
Purpose: implements the concrete proto importer module that demuxes winscope-related `TracePacket` fields and winscope extensions. Important symbols are the constructor registrations (`RegisterForField(...)`), `TokenizePacket` special-casing `ProtologViewerConfig`, `ParseTracePacketData`, `ParseWinscopeExtensionsData`, and per-extension parsers for IME data. Dependencies are many parser classes, descriptor registration via `kWinscopeDescriptor`, stats tracking, args parsing, and winscope proto mapping. Integration role is the hub that wires raw trace packets to domain-specific winscope parsers and flushes `shell_transitions_tracker_` in `OnEventsFullyExtracted()`. Risks/study: winscope extensions are parsed via an `if/else if` chain, so only one extension field is handled per packet in this code path.
