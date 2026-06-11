# Research: sources/perfetto/src/trace_processor/importers/proto/profile_module.h

Source group: `group-007515-82c9442b31b7`
Grouped report: `Docs/researches/groups/group-007515-82c9442b31b7_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/profile_module.h`
- Purpose: declares `ProfileModule` as a `ProtoImporterModule` specialization for profiling packets.
- Key symbols: overridden `TokenizePacket`, `ParseTracePacketData`, `OnEventsFullyExtracted`; private helpers split by profiling domain; member `PerfSampleTracker perf_sample_tracker_`.
- Dependencies/integration: module plugs into the generic proto-importer dispatch layer and depends on `PacketSequenceStateGeneration` for per-sequence state.
- Risks/study notes: header usefully documents the division between chrome stack sampling, perf-event sampling, and heap profiling.
