# Research: sources/perfetto/include/perfetto/tracing/internal/track_event_internal.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/internal/track_event_internal.h`
- Purpose: backend-heavy support for track-event tracing: registry management, enable/disable, event writing, interning, clocks, and session observers.
- Important symbols: `TraceTimestamp`, `TrackEventSessionObserver`, `TrackEventTlsStateUserData`, `TrackEventTlsState`, `TrackEventIncrementalState`, `TrackEventInternal`, `WriteEvent`, `WriteTrackDescriptorIfNeeded`, `ResetIncrementalStateIfRequired`, `GetTraceTime`, `kDefaultTrack`.
- Dependencies/integration: consumes `TraceWriterBase`, `EventContext`, category registries, `TrackRegistry`, interned-data pbzero messages, and `TrackEventDataSource` callbacks.
- Risks/study notes: incremental state is sequence-scoped and reused aggressively to avoid reallocations. Dynamic category enablement is cached per sequence. `TrackEventTlsState` constructor reads config under a locked data-source handle, so config visibility depends on session locking discipline.
