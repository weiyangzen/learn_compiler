# Research: sources/perfetto/include/perfetto/tracing/internal/track_event_legacy.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/internal/track_event_legacy.h`
- Purpose: compatibility layer for Chromium-style legacy trace-event macros and IDs.
- Important symbols: `legacy::TraceEventFlag`, global phase/flag constants when `PERFETTO_ENABLE_LEGACY_TRACE_EVENTS`, `ConvertThreadId`, `LegacyTraceId` with `LocalId/GlobalId/WithScope`, `TrackEventLegacy`, `PossiblyNull`.
- Dependencies/integration: used by legacy branches in `track_event_data_source.h` and macros. Writes into `TrackEvent::LegacyEvent` pbzero submessage.
- Risks/study notes: many code paths are conditionally compiled out. `LegacyTraceId` has platform-specific overloads to avoid integer-type ambiguity. Unsupported/partially supported legacy flags are documented in `NeedLegacyFlags`.
