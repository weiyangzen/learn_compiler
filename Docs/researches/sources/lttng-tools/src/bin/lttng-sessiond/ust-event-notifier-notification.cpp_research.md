# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-event-notifier-notification.cpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-event-notifier-notification.cpp`
- Purpose: implements fixed-header reads for UST event notifier notifications arriving on a monitoring pipe.
- Important symbols: `read_event_notifier_notification_header(int pipe_fd)` reads `lttng_ust_abi_event_notifier_notification`, then returns `{ token, capture_buf_size }` as `nonstd::optional`.
- Dependencies/integration: depends on `lttng_read()` for pipe IO, `PERROR` logging, and the UST ABI struct from `<lttng/ust-ctl.h>`; caller is expected to drain the variable-size capture payload afterward.
- Risks/study notes: short reads are treated as hard failures; correctness assumes pipe writes are `< PIPE_BUF` and therefore atomic, which is stated in comments but enforced elsewhere.
