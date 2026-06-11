# Research: sources/lttng-modules/src/lttng-ring-buffer-client.h

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-ring-buffer-client.h`
Purpose: master template implementing recorder-channel transport operations on top of the lib ring buffer.

Important symbols/configuration: defines on-disk packet header layout (`struct packet_header`), per-event header encoding (`compact` vs `large`), `record_header_size()`, `lttng_write_event_header[_slow]()`, transport callbacks for reserve/commit/write, and `lttng_relay_transport` registration.

Dependencies: lib ring buffer API, trace clock, channel/event/context internals, transport registry in `lttng-events.c`, and compile-time mode/output macros from wrapper `.c` files.

Integration role: this is the actual data-plane implementation for normal tracing channels. `lttng_channel_buffer_create()` binds session channels to this transport’s `channel_create`, and recorder fast paths use its `event_reserve/write/commit`.

Risks: ABI-sensitive packet and event header layout must remain consistent with trace readers; header mode selection depends on event count thresholds (`<31` compact else large); reservation path manipulates per-CPU state and must always pair `get_cpu/put_cpu`.

Study notes: if studying trace binary format, focus on `packet_header`, `record_header_size()`, and `lttng_write_event_header()`. The rest is transport plumbing.
