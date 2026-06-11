# Research: sources/lttng-tools/include/lttng/notification/channel.h

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/notification/channel.h`
Public API for connecting to the session daemon’s notification endpoint, subscribing to trigger conditions, and pulling notifications. Key symbols are the opaque `lttng_notification_channel`, status enum, `create`, `subscribe`, `unsubscribe`, `has_pending_notification`, `get_next_notification`, and `destroy`. Integration role is the client-facing side of the internal notification protocol. Study note: the status enum distinguishes dropped notifications, closed channels, and interrupted waits, which matters for robust consumers.
