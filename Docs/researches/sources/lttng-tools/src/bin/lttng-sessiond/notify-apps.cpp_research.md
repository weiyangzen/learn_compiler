# Research: sources/lttng-tools/src/bin/lttng-sessiond/notify-apps.cpp

Source group: `group-007321-5d5c2020db5b`
Grouped report: `Docs/researches/groups/group-007321-5d5c2020db5b_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/notify-apps.cpp`

Purpose: background thread that receives per-application UST notify sockets from a dispatch pipe, polls them, and forwards notifications into `ust_app_recv_notify()`.

Important symbols/configuration:
- `thread_notifiers`: quit pipe plus `apps_cmd_notify_pipe_read_fd`.
- `thread_application_notification()`: creates a poll set over the dispatch pipe, quit pipe, and dynamically added app sockets.
- On new socket receipt from `apps_cmd_notify_pipe_read_fd`, it adds the socket to poll or closes it if fd budget is exhausted.
- On app socket activity:
  - `ust_app_recv_notify()` handles input.
  - failure or hangup removes from poll and calls `ust_app_notify_sock_unregister()`.

Dependencies:
- `lttng_poll`, `lttng_pipe`, health subsystem, fd accounting via `lttng_fd_put()`.
- UST app management helpers from elsewhere (`ust_app_recv_notify`, `ust_app_notify_sock_unregister`).

Integration role:
- Complements the registration thread by handling steady-state async notifications from already-registered UST apps.

Risks:
- Partial read of dispatched socket fd from the pipe is treated as fatal.
- Hitting poll/fd limits silently drops the new notify socket after close; application behavior then depends on retry paths outside this file.

Study notes:
- This thread never creates sockets itself; it only accepts ownership of fds passed by another thread.
- Cleanup path marks health errors only when `err` stayed non-zero.
