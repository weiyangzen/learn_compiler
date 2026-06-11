# Research: sources/perfetto/src/tracing/track_event_legacy.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/track_event_legacy.cc`
Legacy event compatibility logic. `legacy::ConvertThreadId` is an unreachable DCHECK path for the current-thread sentinel, and `internal::LegacyTraceId::Write` maps legacy ID/scope/flow flags onto the modern protobuf fields, including local-ID mangling with `ProcessTrack::Current().uuid` to avoid collisions.
