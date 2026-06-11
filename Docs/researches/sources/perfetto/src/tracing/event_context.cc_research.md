# Research: sources/perfetto/src/tracing/event_context.cc

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/event_context.cc`
Purpose: RAII wrapper around a track-event packet being populated. On destruction it flushes any buffered interned data into the trace packet before the packet finalizes.

Important symbols/config: constructor wiring `trace_packet_` and `event_`, destructor logic for `serialized_interned_data`, `AddDebugAnnotation()` overloads, and TLS user-data getters/setters. Dependencies include track-event interned-field helpers, `TracePacket` pbzero types, and TLS/incremental state internals.

Integration/risk notes: the destructor side effect is important: interned data is accumulated off-packet and appended only when the event context ends. If `trace_packet_` is moved away/null, that flush is skipped by design, so ownership flow matters.
