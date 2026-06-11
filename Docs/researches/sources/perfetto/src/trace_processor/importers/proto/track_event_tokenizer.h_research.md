# Research: sources/perfetto/src/trace_processor/importers/proto/track_event_tokenizer.h

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/track_event_tokenizer.h`
Purpose: declares the tokenizer half of TrackEvent import. It exposes packet handlers for range-of-interest, descriptors, thread descriptors, and actual TrackEvents.

Important symbols: private helpers include `TokenizeThreadDescriptor`, templated `AddExtraCounterValues`, `TokenizeLegacySampleEvent`, and three error-recording helpers that annotate packets with offsets, UUIDs, or sequence IDs. State includes the shared context/tracker/module context, an embedded `LegacyV8CpuProfileTracker` plus sorter stream, and preinterned string IDs for common metadata. Study note: the header shows this class is responsible for both syntactic decoding and some semantic normalization, not just byte slicing.
