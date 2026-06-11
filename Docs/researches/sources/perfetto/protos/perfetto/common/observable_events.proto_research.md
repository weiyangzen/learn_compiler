# Research: sources/perfetto/protos/perfetto/common/observable_events.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/common/observable_events.proto`
- Purpose: notification schema for observable tracing-service events.
- Important symbols: `ObservableEvents.Type`, `DataSourceInstanceState`, `DataSourceInstanceStateChange`, `CloneTriggerHit`.
- Integration role: payload for `ConsumerPort.ObserveEvents()` and advertised capability in `TracingServiceCapabilities`.
- Risks: comments mention OR-flag-like internal use while enum values are still fixed protocol numbers; versioned event meanings matter for client compatibility.
- Study notes: `TYPE_ALL_DATA_SOURCES_STARTED` is synchronization-oriented, not just informational.
