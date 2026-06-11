# Research: sources/lttng-tools/src/bin/lttng-sessiond/register.cpp

Source group: `group-007321-5d5c2020db5b`
Grouped report: `Docs/researches/groups/group-007321-5d5c2020db5b_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/register.cpp`

Purpose: application registration thread for UST apps: accept connections on the app UNIX socket, receive registration messages, and enqueue `ust_command` objects for another thread.

Important symbols/configuration:
- `thread_state`: quit pipe, `ust_cmd_queue *`, ready semaphore, running flag, application socket.
- `create_application_socket()`:
  - creates UNIX socket at `the_config.apps_unix_sock_path.value`,
  - sets CLOEXEC,
  - chmods to `0666`.
- `notify_ust_apps()`: wakes applications via shared-memory futex (`shm_ust_get_mmap`, `futex_wait_update`).
- `thread_application_registration()`:
  - listens on socket,
  - polls application socket + quit pipe,
  - accepts app connection,
  - sets socket timeouts from `the_config.app_socket_timeout`,
  - receives registration with `ust_app_recv_registration`,
  - enqueues `ust_command` into wait-free queue `cds_wfcq_enqueue`,
  - wakes consumer via `futex_nto1_wake`.
- Startup uses semaphore to report initialization success/failure back to launcher.

Dependencies:
- Health subsystem, `lttng_poll`, futex/shm helpers, `ust_cmd_queue`, fd accounting.
- Global config and app registration helpers.

Integration role:
- Front door for UST applications joining the tracing session daemon.

Risks:
- Socket permissions are world read/write by design; security depends on higher-layer credential validation.
- On many failures the thread keeps running, but specific poll errors are fatal and stop registration entirely.
- Queue handoff ownership is manual: allocated `ust_command` is freed in another thread.

Study notes:
- The comment about the session list lock acting as a multi-session lock in `session.hpp` helps explain why registration is decoupled into queueing rather than applying immediately here.
