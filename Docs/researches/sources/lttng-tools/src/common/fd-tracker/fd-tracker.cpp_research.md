# Research: sources/lttng-tools/src/common/fd-tracker/fd-tracker.cpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/fd-tracker/fd-tracker.cpp`
Implements a capacity-enforcing file-descriptor tracker that distinguishes suspendable filesystem handles from unsuspendable fds and uses LRU-style suspension/restoration. Important symbols are `fd_tracker_create/destroy`, `fd_tracker_open_fs_handle`, `fd_tracker_open_unsuspendable_fd`, `fd_tracker_close_unsuspendable_fd`, the internal `fs_handle_tracked` type with its suspend/restore/get_fd/put_fd/unlink/close hooks, and statistics/logging helpers. Dependencies are broad: directory-handle and inode helpers, URCU hash tables/lists, pthread mutexes, file opening/stat/lseek/close syscalls, and optional mode storage. Integration role: this is resource-governance infrastructure for components that may hit process fd limits while still needing many logical file handles. Risks/study notes: lock ordering is crucial (`tracker->lock` outside `handle->lock`), suspension assumes the path can be reopened and the inode is unchanged, and error paths intentionally trade strictness for survivability when close/unlink operations fail.
