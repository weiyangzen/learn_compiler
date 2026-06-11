# Research: sources/lttng-tools/src/common/fd-tracker/utils-poll.cpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/fd-tracker/utils-poll.cpp`
Provides fd-tracker-aware wrappers around the poll compatibility layer, specifically handling the `epoll` backend as an unsuspendable fd. Important functions are `fd_tracker_util_poll_create()` and `fd_tracker_util_poll_clean()`, with internal `open_epoll`/`close_epoll` callbacks under `HAVE_EPOLL`. Dependencies are `utils.hpp` and the poll compatibility API. Integration role: this is adapter glue so poll/epoll descriptors participate in tracker accounting without special-case logic elsewhere. Study note: the non-`HAVE_EPOLL` branch bypasses tracking because the fallback poll implementation apparently does not create a persistent fd.
