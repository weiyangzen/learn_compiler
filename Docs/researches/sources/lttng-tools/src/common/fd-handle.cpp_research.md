# Research: sources/lttng-tools/src/common/fd-handle.cpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/fd-handle.cpp`
Implements a small C refcounted wrapper around a file descriptor using Userspace RCU refs. Important symbols are `fd_handle_create`, `fd_handle_get`, `fd_handle_put`, `fd_handle_get_fd`, `fd_handle_copy`, and the private `fd_handle_release()` that closes the fd on final release. Dependencies are `urcu/ref.h`, `unistd.h`, logging, and the `container_of` helper. Integration role: this is the legacy C counterpart to newer C++ RAII wrappers, useful where shared ownership rather than move-only ownership is needed. Study note: `fd_handle_copy()` duplicates the underlying fd with `dup()`, so copied handles are independent at the kernel-fd level rather than just incrementing the same wrapper refcount.
