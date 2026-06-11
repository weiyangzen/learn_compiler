# Research: sources/lttng-tools/src/common/daemonize.cpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/daemonize.cpp`
- Purpose: implements `lttng_daemonize()` by forking, creating a new session, optionally redirecting stdio to `/dev/null`, and making the parent wait until the child signals readiness through a shared completion flag.
- Important symbols: `lttng_daemonize(pid_t *child_ppid, int *completion_flag, int close_fds)`, `setsid()`, `chdir("/")`, `dup2()` to `_PATH_DEVNULL`, `waitpid(..., WNOHANG)`, `CMM_LOAD_SHARED`.
- Dependencies/integration/risks: integrates with daemon startup code that must flip `*completion_flag`; the parent busy-waits with `sleep(1)`, so readiness latency is coarse; if the child exits before signaling, parent returns error; ownership of synchronization is outside this file.
