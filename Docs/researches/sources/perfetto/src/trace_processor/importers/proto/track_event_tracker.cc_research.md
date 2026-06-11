# Research: sources/perfetto/src/trace_processor/importers/proto/track_event_tracker.cc

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/track_event_tracker.cc`
Purpose: central track-resolution and track-interning engine for TrackEvent descriptors. It maps descriptor UUIDs to concrete thread/process/global tracks or merged-track factories, handles pid/tid namespace translation, synthetic TIDs, and incremental counter normalization.

Important symbols/configuration: blueprint constants define how thread/process/global slice and counter tracks are materialized, including merged-track dimensions. `ReserveDescriptorTrack` validates descriptor reuse; `ResolveDescriptorTrackImpl` resolves scope and detects pid/tid reuse; `InternDescriptorTrackImpl` creates concrete tracks or `TrackCompressor::TrackFactory` instances; `ConvertToAbsoluteCounterValue` applies unit multipliers and sequence-local incremental accumulation. Dependencies: `TrackTracker`, `TrackCompressor`, `ProcessTracker`, `ProcessTrackTranslationTable`, `ImportLogsTracker`, `TrackEventSequenceState`. Risks/study notes: track hierarchy validation is capped at 100 ancestors and rejects loops/missing parents; naming/backcompat rules are subtle, especially for default/root/non-root promotion and merge behavior.
