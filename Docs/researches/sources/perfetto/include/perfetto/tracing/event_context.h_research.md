# Research: sources/perfetto/include/perfetto/tracing/event_context.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/tracing/event_context.h`
Public helper passed to typed track-event lambdas, enabling direct access to the `TrackEvent` proto, traced submessages, and ad hoc debug annotations. Important symbols are `event<EventType>()`, `Wrap`, templated `AddDebugAnnotation`, `GetIncrementalState`, debug/dynamic-name filtering queries, and TLS user-data accessors keyed by arbitrary pointers. Dependencies include protozero message handles, internal track-event state, `TracedProto`, and generated `trace_packet.pbzero.h`; integration role is the customization surface for advanced event emission beyond simple macro args. Risks/study notes: several methods are explicitly experimental, filtering behavior depends on internal TLS flags, and binary compatibility of `event<EventType>()` subclasses is enforced only by a `sizeof` static_assert.
