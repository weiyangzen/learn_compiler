# Research: sources/lttng-modules/include/lttng/event-notifier-notification.h

Source group: `group-007303-6761360bc27f`
Grouped report: `Docs/researches/groups/group-007303-6761360bc27f_research.md`

## `sources/lttng-modules/include/lttng/event-notifier-notification.h`
- Public declaration for sending an event notifier notification from kernel instrumentation code.
- The single function, `lttng_event_notifier_notification_send(...)`, takes the event notifier object, interpreter stack data, probe context, and notification context, so it sits at the boundary between event matching/capture and transport delivery.
- Depends on `<lttng/events.h>` for the opaque types used in the signature.
- Risks/study notes: this header is pure API surface; behavior, buffering, and failure modes are not visible here and must be studied in the implementation.
