# Research: sources/lttng-tools/src/common/compat/poll.cpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/compat/poll.cpp`
- Purpose: runtime implementation of a unified polling abstraction, with separate epoll-backed and poll-backed engines plus dynamic event-array resizing.
- Important symbols: `compat_epoll_*` or `compat_poll_*`, `resize_poll_event`, max-size discovery (`/proc/sys/fs/epoll/max_user_watches` or `RLIMIT_NOFILE`), update/shuffle logic for poll fallback.
- Dependencies/integration: tied to `compat/poll.hpp`, default poll-size config, logging, low-level I/O helpers, and platform feature macros.
- Risks/study notes: behavior deliberately tolerates some `epoll_ctl` errors (`EEXIST`, `ENOSPC`, `EPERM`, `ENOENT`) as non-fatal; poll fallback compacts active entries after `poll()` to emulate epoll-style result iteration; `nb_fd == 0` is treated as invalid wait.
