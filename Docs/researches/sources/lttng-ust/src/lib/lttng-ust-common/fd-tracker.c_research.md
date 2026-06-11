# Research: sources/lttng-ust/src/lib/lttng-ust-common/fd-tracker.c

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-common/fd-tracker.c`
Maintains a mutex-protected hash table of FDs owned by LTTng-UST and provides safe wrappers for `close`, `fclose`, `closefrom`, and `close_range` that refuse to close tracked descriptors. Important mechanics are TLS nest counter `ust_fd_mutex_nest`, `ust_safe_guard_fd_mutex`, `lttng_ust_fd_tracker_init()`, `lttng_ust_lock_fd_tracker()`, `lttng_ust_add_fd_to_tracker()`, and the range-splicing logic in `lttng_ust_safe_close_range_fd()`. Risks/study points: signal masking and cancel-state suppression are part of correctness, stdio FDs 0-2 are forcibly duplicated away, many invariants are enforced with `assert`, and fork reinitialization explicitly clears inherited table state.
