# Research: sources/lttng-tools/tests/regression/kernel/select_poll_epoll.cpp

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/regression/kernel/select_poll_epoll.cpp`
- Large negative/edge-case syscall exerciser for `select`, `pselect6`, `poll`, `ppoll`, `epoll_wait`, and `epoll_pwait`, including invalid pointers, invalid FDs, overflow-sized arrays, concurrent buffer mutation, and `munmap()` races.
- Main symbols are the `test_cases[]` table, `run_working_cases()`, many `test_*` helpers, and the CLI in `main()` built on `popt`; validation metadata is emitted as JSON into a file.
- Depends on Linux syscall interfaces, pthreads, `popt`, and local logging/time helpers from `src/common`. The paired Python validator consumes the trace plus the emitted validation file.
- Visible risks: the source intentionally invokes UB/crash scenarios, so build flags and runtime isolation matter; the `#ifdef sys_pselect6_time64`/`sys_ppoll_time64` branches look typo-prone against the later `SYS_*` usage, which likely suppresses the intended time64 paths.
