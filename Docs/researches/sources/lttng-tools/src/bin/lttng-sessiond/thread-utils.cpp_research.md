# Research: sources/lttng-tools/src/bin/lttng-sessiond/thread-utils.cpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/thread-utils.cpp`
Provides main-thread quit-pipe primitives: init, wait with poll timeout, notify, close, and helper to seed a per-thread poll set with the quit pipe. Dependencies include `pipe`, `fcntl(FD_CLOEXEC)`, `lttng_poll_*`, and utility wrappers like `notify_thread_pipe()`/`utils_close_pipe()`. Integration role: standardized shutdown signaling channel shared by sessiond threads. Risks/study notes: `sessiond_wait_for_main_quit_pipe()` treats `EINTR` like timeout; callers must interpret `1/0/-1` precisely.
