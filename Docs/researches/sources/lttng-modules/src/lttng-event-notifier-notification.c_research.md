# Research: sources/lttng-modules/src/lttng-event-notifier-notification.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-event-notifier-notification.c`
- Purpose: builds and sends event-notifier notifications, including optional capture payloads encoded as MessagePack and written to an event-notifier ring buffer.
- Important symbols: `struct lttng_event_notifier_notification`, `CAPTURE_BUFFER_SIZE`, capture helpers for enums/sequences/scalars, `notification_init()`, `notification_send()`, `record_error()`, exported `lttng_event_notifier_notification_send()`.
- Dependencies/integration: depends on bytecode interpreter outputs, msgpack writer APIs, probe user-memory copy helpers, event-notifier group ring-buffer ops, and optional error counters.
- Risks/study notes: capture buffer is fixed at 512 bytes to stay below kernel stack limits; failed/interpreter-invalid captures degrade to MsgPack `nil`; `validate_buffer_len()` reserves room for remaining empty captures, so partial encoding can be rolled back safely with saved writer positions.
