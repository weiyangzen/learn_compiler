# Research: sources/lttng-tools/src/bin/lttng-sessiond/health.cpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/health.cpp`
- Purpose: implements the dedicated health-check thread serving health status over a Unix socket.
- Important symbols: `thread_notifiers` carries a quit pipe and readiness semaphore; `thread_manage_health()` creates/listens on `the_config.health_unix_sock_path`, polls both socket and quit pipe, computes a bitmask reply from `health_check_state()`, and returns it to clients.
- Dependencies/configuration: uses `lttng_poll_*`, `lttcomm_*` Unix socket helpers, `utils_get_group_id`, `utils_set_fd_cloexec`, `the_config`, and the global `the_health_sessiond`. Root execution changes ownership/permissions on the socket path.
- Integration role: started from `main.cpp` and acts as a control-plane service exposing per-thread health bits for external tools.
- Risks/study notes: readiness signaling is explicit, but `sem_init()`/`sem_wait()`/`sem_post()` return values are unchecked; error paths unlink the health socket and close the listener, so socket-path correctness in `the_config` is critical.
