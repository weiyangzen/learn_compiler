# Research: sources/perfetto/include/perfetto/tracing/internal/write_track_event_args.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/internal/write_track_event_args.h`
- Purpose: variadic argument writer for `TRACE_EVENT` payloads, supporting debug annotations, typed proto fields, and lambda customizers.
- Important symbols: `WriteTrackEventArgs` overload set, SFINAE checks `IsValidTraceLambda`, `IsValidTraceLambdaTakingReference`, `IsFieldMetadataType`.
- Dependencies/integration: writes through `EventContext`, `TracedProto`, and `track_event_args.h` field metadata.
- Risks/study notes: old-style lambdas taking `EventContext` by value must be last because they consume the context. Typed fields are restricted to `TrackEvent` or its extensions via static assertions.
