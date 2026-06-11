# Research: sources/perfetto/src/trace_processor/importers/proto/track_event_thread_descriptor.h

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/track_event_thread_descriptor.h`
Purpose: stores persistent pid/tid identity for a packet sequence outside resettable incremental state. This is meant to survive every transition, including `SEQ_INCREMENTAL_STATE_CLEARED`.

Important symbols: `Set` copies pid/tid from a `ThreadDescriptor::Decoder`, while `tid()` conditionally synthesizes a unique TID via `CreateSyntheticTid`. Integration role: this persistent identity is kept directly on `PacketSequenceStateGeneration` per the comments, complementing `TrackEventSequenceState`. Risk/study note: the file is header-only and simple, but the synthetic-TID toggle is semantically important for sandboxed Chrome threads.
