# Research: sources/perfetto/src/trace_processor/importers/proto/track_event_tokenizer.cc

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/track_event_tokenizer.cc`
Purpose: performs first-pass TrackEvent packet decoding, validation, timestamp/counter normalization, and event-stream emission. It also handles legacy V8 sample extraction from TrackEvent debug annotations.

Important symbols/configuration: `TokenizeTrackDescriptorPacket` reserves descriptor tracks with parent/order/merge/counter metadata; `TokenizeThreadDescriptor` seeds sequence state and persistent thread descriptor; `TokenizeTrackEventPacket` resolves timestamps from delta/absolute/packet timestamps, converts incremental counters via `TrackEventTracker`, populates `TrackEventData`, and pushes to `module_context_->track_event_stream`. Dependencies include `ClockTracker`, `ProcessTracker`, `TrackEventSequenceState`, `TrackEventTracker`, `TraceSorter`, and legacy V8 profile utilities. Risks/study notes: there is extensive error accounting via `ImportLogsTracker`; track event defaults and packet-sequence validity are critical, and malformed extra-counter UUID/value alignment short-circuits packet handling.
