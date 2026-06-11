# Research: sources/lttng-modules/src/lttng-ring-buffer-event-notifier-client.c

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-ring-buffer-event-notifier-client.c`
Purpose: template instantiation for the event-notifier ring buffer transport.

Important symbols/configuration: sets discard mode, name `"event-notifier"`, and output `RING_BUFFER_NONE`.

Dependencies: shared event-notifier client template.

Integration role: registers the `"relay-event-notifier"` transport consumed by `lttng_event_notifier_group_create()`.

Risks: semantics come from the included template.

Study notes: only meaningful together with `lttng-ring-buffer-event-notifier-client.h`.
