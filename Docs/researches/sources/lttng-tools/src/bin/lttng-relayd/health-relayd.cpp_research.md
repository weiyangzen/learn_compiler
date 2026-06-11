# Research: sources/lttng-tools/src/bin/lttng-relayd/health-relayd.cpp

Source group: `group-007314-291b65429b16`
Grouped report: `Docs/researches/groups/group-007314-291b65429b16_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/health-relayd.cpp`
- Purpose: implements the health-check server thread for relayd over a Unix socket, answering `HEALTH_CMD_CHECK` requests with per-thread health bits.
- Important symbols/configuration: `health_quit_pipe`; `health_unix_sock_path`; environment override `LTTNG_RELAYD_HEALTH_ENV`; `setup_health_path()` builds the default path under the relayd rundir; the poll loop monitors the quit pipe and listening socket, accepts one client at a time, and sets `reply.ret_code` bits when `health_check_state()` reports failure.
- Dependencies/integration: uses relay-global FD tracking, poll helpers, sessiond Unix-socket helpers, runtime path utilities, and the global `health_relayd` registry defined elsewhere; notifies readiness through `lttng_relay_notify_ready()` and stops the daemon on internal failure with `lttng_relay_stop_threads()`.
- Risks/study notes: filesystem permissions are the only visible access control; the thread handles clients serially; `LTTNG_ASSERT(msg.cmd == HEALTH_CMD_CHECK)` makes malformed input a debug-time logic failure rather than a negotiated protocol error.
