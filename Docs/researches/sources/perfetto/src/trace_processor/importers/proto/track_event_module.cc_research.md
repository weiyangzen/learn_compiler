# Research: sources/perfetto/src/trace_processor/importers/proto/track_event_module.cc

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/track_event_module.cc`
Purpose: wires TrackEvent handling into the proto importer pipeline. The constructor registers `TracePacket` field numbers for range-of-interest, event, track, thread, and process descriptors, constructs a shared `TrackEventTracker`, and preloads descriptor sets for TrackEvent plus Chrome/Android/GPU extensions into `context->descriptor_pool_`.

Important symbols/configuration: `TokenizePacket` dispatches to `TrackEventTokenizer`; `ParseTracePacketData` dispatches descriptor parsing to `TrackEventParser` and treats `kTrackEventFieldNumber` here as a fatal misuse (`PERFETTO_DFATAL`). Integration role: tokenization and parse are split, with `ParseTrackEventData` separately invoked for already-extracted event payloads and `OnFirstPacketOnSequence` / `OnEventsFullyExtracted` forwarded to the tracker/parser. Risk/study note: legacy `ThreadDescriptor`/`ProcessDescriptor` paths are still kept for Chrome backcompat, so behavior spans both old and new descriptor schemes.
