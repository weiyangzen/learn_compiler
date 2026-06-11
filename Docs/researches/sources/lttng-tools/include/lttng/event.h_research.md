# Research: sources/lttng-tools/include/lttng/event.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event.h`
Purpose: large legacy/public descriptor API for events, event rules, instrumentation-point discovery, contexts, and enable/disable operations. Important symbols: enums for event types, loglevel domains, context types, field types, syscall flags; major structs `lttng_event`, `lttng_event_context`, `lttng_event_field`, probe/function attr structs; operational APIs for listing events/tracepoints/syscalls, creating/destroying event descriptors, context addition, filter/exclusion/probe-location accessors, and enabling/disabling events. Dependencies: handle API, userspace-probe API, constants from other public headers. Integration role: older core control-plane surface and compatibility layer; newer event-rule abstractions can still bridge back to `lttng_event` internally. Risks/study notes: this header mixes descriptor semantics and operational commands, with many domain/type-dependent invariants; `lttng_event` has ABI-sensitive fixed layout plus an `extended` sidecar pointer, so zero-init and lifecycle rules are important.
