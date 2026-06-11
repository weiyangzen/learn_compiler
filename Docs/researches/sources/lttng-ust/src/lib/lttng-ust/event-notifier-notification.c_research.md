# Research: sources/lttng-ust/src/lib/lttng-ust/event-notifier-notification.c

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/event-notifier-notification.c`
Implements event-notifier notification emission with capture serialization to MessagePack and atomic nonblocking delivery over a pipe. Important pieces are `CAPTURE_BUFFER_SIZE` bound to `PIPE_BUF`, `notification_init/send`, capture handlers for enum/sequence/blob, and `record_error()`; risk/study note: probe-path code avoids dynamic allocation, drops to nil captures on serialization failure/space pressure, and aborts on unexpected write errors while only counting `EAGAIN` as a recoverable delivery failure.
