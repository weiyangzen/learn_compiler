# Research: sources/perfetto/src/trace_processor/importers/gecko/gecko_trace_parser.h

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/gecko/gecko_trace_parser.h`
- Purpose: declares Gecko parser sink for sorter output.
- Important symbols: `Parse(int64_t, GeckoEvent)` plus per-variant helpers.
- Dependencies: `GeckoEvent`, `TraceSorter::Sink`, `TraceProcessorContext`.
- Integration role: narrow sink interface used by `GeckoTraceTokenizer`’s sorter stream.
- Risks: no explicit error surface; malformed events must be handled defensively in implementation.
