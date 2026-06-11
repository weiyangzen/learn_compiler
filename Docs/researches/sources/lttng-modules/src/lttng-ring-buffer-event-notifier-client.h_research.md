# Research: sources/lttng-modules/src/lttng-ring-buffer-event-notifier-client.h

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-ring-buffer-event-notifier-client.h`
Purpose: transport template for event notifier notifications, using a per-channel/global buffer and a minimal record header carrying payload length.

Important symbols/configuration: `struct event_notifier_record_header { u32 payload_len; }`; `client_record_get()` parses records for readers; `lttng_write_event_notifier_header()` writes payload size; `lttng_packet_avail_size()` supports metadata-like packet space queries.

Dependencies: lib ring buffer API, LTTng transport registry, notifier-group object, and generic buffer read/write helpers.

Integration role: backing storage for notifications emitted by event notifier events. Unlike normal trace data, there is no timestamped packet schema and most introspection callbacks return `-ENOSYS`.

Risks: many stream metadata callbacks intentionally unsupported; consumers must rely on record parsing rather than normal packet metadata. Buffer is per-channel and writer-wakeup based, so behavior differs from recorder transports.

Study notes: focus on how much simpler the wire format is compared with normal trace packets: just a length-prefixed payload in a global channel.
