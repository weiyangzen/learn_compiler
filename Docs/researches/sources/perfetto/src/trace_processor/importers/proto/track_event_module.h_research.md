# Research: sources/perfetto/src/trace_processor/importers/proto/track_event_module.h

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/track_event_module.h`
Purpose: declares the `ProtoImporterModule` implementation for TrackEvent traces. It owns the three core collaborators: `TrackEventTracker`, `TrackEventTokenizer`, and `TrackEventParser`.

Important symbols: overrides `TokenizePacket`, `ParseTracePacketData`, `OnFirstPacketOnSequence`, and `OnEventsFullyExtracted`; adds `ParseTrackEventData` as a TrackEvent-specific parse entrypoint. Dependencies are explicit in includes: packet-sequence state, parser/tokenizer, parser types, and `TracePacket` pbzero. Study note: the header shows module boundaries cleanly; the shared tracker lifetime is central because tokenizer and parser both depend on the same descriptor/counter state.
