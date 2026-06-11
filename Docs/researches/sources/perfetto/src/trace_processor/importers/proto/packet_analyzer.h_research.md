# Research: sources/perfetto/src/trace_processor/importers/proto/packet_analyzer.h

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/packet_analyzer.h`
- Purpose: defines an extension interface for analyzing packets plus annotations outside the main parser pipeline.
- Key symbols: `PacketAnalyzer`, `SampleAnnotation`, `ProcessPacket`, `OnEventsFullyExtracted`, static `Get`.
- Dependencies/integration: hangs off `TraceProcessorContext::content_analyzer`; uses `TraceBlobView` and interned `StringId` annotations.
- Risks/study notes: interface assumes two-phase lifecycle; no default no-op behavior beyond destructor.
