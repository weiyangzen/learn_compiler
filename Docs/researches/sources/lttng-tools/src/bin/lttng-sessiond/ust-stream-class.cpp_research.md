# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-stream-class.cpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-stream-class.cpp`
- Purpose: implements UST stream-class/channel schema management, including event deduplication, event-id allocation, and synthetic CTF header/context generation.
- Important symbols/configuration: LFHT hash/match helpers compare event name, log level, payload, and model URI; `create_event_header()` builds compact/large CTF event-record headers with enum+variant layout; `create_packet_context()` builds standard packet fields and conditionally includes `cpu_id` for per-CPU buffers; `add_event()` inserts or reuses `event_class` objects.
- Dependencies/integration: depends on generic trace schema types, `recording_channel_configuration` buffer-allocation policy, RCU hash tables, and `ust-event-class`; callbacks notify the owning trace class when a channel becomes registered or an event is added.
- Risks: event uniqueness comment mentions name/signature, but runtime matching also includes log level, payload, and model URI while ignoring `signature`; per-UID mode reuses existing events, per-PID treats duplicates as invalid input; event-id exhaustion is explicitly guarded.
- Study notes: `event_context()` is only valid after registration; `_accept_on_event_classes()` sorts by event id before visitor emission, which stabilizes metadata ordering despite hash-table storage.
