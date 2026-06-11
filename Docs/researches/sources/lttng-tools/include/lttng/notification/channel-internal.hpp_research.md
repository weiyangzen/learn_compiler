# Research: sources/lttng-tools/include/lttng/notification/channel-internal.hpp

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/notification/channel-internal.hpp`
Internal protocol and state for notification channels. It defines versioning constants, on-wire message types/headers, handshake and command-reply structs, pending-notification queue nodes, and the real `lttng_notification_channel` with mutex, socket, queued notifications, payload buffer, and negotiated protocol version. Dependencies on pthreads, URCU lists, payload helpers, and a unique_ptr deleter show this is active C/C++ runtime state, not just wire structs. Main risks are concurrency correctness and handling of interleaved async notifications with sync command replies.
