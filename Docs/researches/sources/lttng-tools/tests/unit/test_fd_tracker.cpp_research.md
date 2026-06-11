# Research: sources/lttng-tools/tests/unit/test_fd_tracker.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/test_fd_tracker.cpp`
- Purpose: exercises the file-descriptor tracker across unsuspendable FDs, suspendable filesystem handles, mixed workloads, cap enforcement, restoration, unlink/rename behavior, and callback error propagation.
- Important symbols: `fd_tracker_create/destroy`, `fd_tracker_open_unsuspendable_fd()`, `fd_tracker_open_fs_handle()`, `fs_handle_get_fd()/put_fd()/unlink()/close()`, `TRACKER_FD_LIMIT 50`, `unknown_fds_count`.
- Dependencies: directory-handle/fs-handle abstractions, `/proc/self/fd` or `/dev/fd` enumeration, URCU thread registration, real file/pipe syscalls.
- Integration role: validates a core resource-management subsystem that lets LTTng exceed a simultaneous-open-FD cap by suspending/restoring handles transparently.
- Risks/study notes: the tests are stateful and OS-environment-sensitive. They assume stable descriptor accounting, rely on temp directories under `/tmp`, and verify behavior by counting live FDs, so runners with unusual inherited FDs are explicitly accounted for but still a potential source of fragility.
