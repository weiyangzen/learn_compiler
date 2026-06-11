# Research: sources/perfetto/src/trace_processor/importers/proto/track_event_sequence_state.h

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/track_event_sequence_state.h`
Purpose: per-packet-sequence custom state for TrackEvent delta decoding. It stores running reference timestamps and per-counter incremental values, surviving `trace_packet_defaults` changes but clearing on packet loss.

Important symbols/configuration: `ClearOnPacketLoss()` returns `true`; `SetReferenceTimestamps` seeds wall/thread/instruction baselines from a descriptor; `IncrementAndGetTrackEventTimeNs`, `...ThreadTimeNs`, `...ThreadInstructionCount`, and `IncrementAndGetCounterValue` advance sequence-local state. Dependencies: `PacketSequenceStateGeneration::CustomState`, `FlatHashMap`, and logging checks. Risks/study notes: correctness assumes producers reestablish descriptor state after packet loss, and comments explicitly note that producer clock-id changes are only expected to be followed by re-emitted descriptors.
