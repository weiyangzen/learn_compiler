# Research: sources/lttng-tools/src/common/fs-handle.cpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/fs-handle.cpp`
- Purpose: implements generic operations on `fs_handle` plus read/write/seek/truncate helpers that borrow and release an underlying fd.
- Important symbols/config: `fs_handle_get_fd`, `fs_handle_put_fd`, `fs_handle_unlink`, `fs_handle_close`, and wrappers around `lttng_read`, `lttng_write`, `ftruncate`, `lseek`.
- Dependencies/integration/risks: depends on the callback contract from `fs-handle-internal.hpp`. Integration role is to let higher layers do I/O without knowing whether fds are permanent or tracker-managed. Study note: every I/O helper must pair `get_fd`/`put_fd`; direct raw-fd caching elsewhere would violate the abstraction.
