# Research: sources/lttng-tools/include/lttng/event-internal.hpp

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-internal.hpp`
Purpose: internal ABI/payload definitions and helpers for `lttng_event`, event contexts, and event fields. Important symbols: packed `*_comm` structs for event, exclusion, probe/function attrs, context payloads, and field payloads; `lttng_event_extended` sidecar for filter/exclusions/probe location; serialize/deserialize/copy/flatten helpers. Dependencies: public `event.h`, error codes, payload views/buffers, userspace probe location internals. Integration role: compatibility bridge between public event descriptors and on-the-wire/sessiond representations. Risks/study notes: payload layout is complex and type-dependent, with several variable-length regions; `lttng_event_extended` comments show two allocation modes (standalone vs flattened list buffer), which is a common ownership hazard.
