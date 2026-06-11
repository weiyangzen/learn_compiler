# Research: sources/perfetto/include/perfetto/tracing/internal/track_event_interned_fields.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/internal/track_event_interned_fields.h`
- Purpose: declares concrete interned-data index types for frequently repeated track-event strings.
- Important symbols: `InternedEventCategory`, `InternedEventName`, `InternedDebugAnnotationName`, `InternedDebugAnnotationValueTypeName`, each derived from `TrackEventInternedDataIndex<...>` with specific `InternedData` field numbers.
- Dependencies/integration: these types connect `TrackEventIncrementalState` interning machinery to specific proto fields.
- Risks/study notes: ABI-visible inheritance and exported destructors suggest out-of-line definitions matter. The header exists partly so Chromium code can share Perfetto interning buffers.
