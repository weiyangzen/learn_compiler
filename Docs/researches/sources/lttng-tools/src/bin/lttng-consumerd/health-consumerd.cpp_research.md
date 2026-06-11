# Research: sources/lttng-tools/src/bin/lttng-consumerd/health-consumerd.cpp

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/src/bin/lttng-consumerd/health-consumerd.cpp`
Purpose: health-check server thread for `lttng-consumerd`. Important symbols: global `health_quit_pipe`, internal `health_unix_sock_path`, `setup_health_path()`, `thread_manage_health_consumerd()`, and `send_unix_sock()`. Depends on consumer type discovery, default socket-path macros, `lttcomm_*` Unix-socket helpers, `lttng_poll_*`, RCU registration, and `health_check_state()`. Integration role: exposes per-thread health status to external clients and decrements `lttng_consumer_ready` only after the socket is ready. Risks/study notes: uses `LTTNG_ASSERT(msg.cmd == HEALTH_CMD_CHECK)` on peer input, unlinks the socket on exit, and relies on correct consumer type/default path mapping.
