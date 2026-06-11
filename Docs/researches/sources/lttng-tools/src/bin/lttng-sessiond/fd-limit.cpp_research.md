# Research: sources/lttng-tools/src/bin/lttng-sessiond/fd-limit.cpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/fd-limit.cpp`
- Purpose: tracks sessiond file-descriptor consumption against a configurable percentage of `RLIMIT_NOFILE`.
- Important symbols: global `fd_count`, per-type `fd_threshold`, `max_nr_fd`; `lttng_fd_get()` atomically reserves descriptors and rejects beyond threshold; `lttng_fd_put()` releases; `lttng_fd_init()` snapshots current limit.
- Dependencies: `getrlimit`, URCU atomics, errno/error helpers.
- Integration role: lightweight admission control used by app registration/dispatch paths before taking more sockets.
- Risks: only one fd type is defined here, so thresholds are coarse; if `getrlimit()` fails, `max_nr_fd` remains whatever static initialization left it at.
- Study notes: subset A uses it in `dispatch.cpp` when closing/releasing failed app sockets.
