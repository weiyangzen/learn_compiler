# Research: sources/rust/src/tools/miri/src/shims/unix/linux/foreign_items.rs

## Purpose
This file implements Linux-specific foreign-item dispatch for Miri. It covers Linux aliases, 64-bit file APIs, `statx`, epoll, eventfd, Linux pthread naming, `gettid`, raw `syscall`, `mmap64`, `mremap`, glibc errno/string functions, signal real-time bounds, and selected std-only startup stubs.

## Important APIs and Data Structures
`TASK_COMM_LEN` models Linux's fixed 16-byte thread-name buffer including the null terminator.

`is_dyn_sym` exposes `gettid` and `statx` as Linux dynamic symbols.

`EvalContextExt::emulate_foreign_item_inner` is the Linux dispatch table. It imports Linux memory shims, Linux-like eventfd, and Linux-like syscall handling.

## Control Flow
File aliases such as `open64`, `pread64`, `pwrite64`, `lseek64`, `ftruncate64`, `posix_fallocate64`, and `readdir64` are decoded with ABI checks and routed into generic fd/fs methods.

Linux-only filesystem and event APIs route to `sync_file_range`, `linux_statx`, `epoll_create1`, `epoll_ctl`, `epoll_wait`, and `eventfd`.

Thread-name operations apply Linux semantics: `pthread_setname_np` reports `ERANGE` for long names and `ENOENT` for missing threads; `pthread_getname_np` requires a buffer of at least `TASK_COMM_LEN`.

`syscall` delegates dynamic syscall emulation to `linux_like::syscall::syscall`. `mmap64` normalizes the 64-bit offset, and `mremap` delegates to `linux/mem.rs`.

Glibc helpers include `__xpg_strerror_r`, `__errno_location`, `__libc_current_sigrtmin`, `__libc_current_sigrtmax`, std-only `pthread_getattr_np`, and std-only `gnu_get_libc_version`.

## Dependencies
This file depends on generic Unix fd/fs/time/string helpers, Linux memory helpers, Linux-like eventfd and epoll traits, syscall dispatch, Miri thread-name state, errno storage, and machine signal constants.

## Integration Points
`unix/foreign_items.rs` delegates here for Linux targets after generic Unix matching fails. This file is the bridge from libc symbols to `linux_like/epoll.rs`, `linux_like/eventfd.rs`, `linux_like/sync.rs` through syscall handling, and `linux/mem.rs`.

## Risks
Linux libc exposes many aliases and version-dependent symbols; this table only implements the subset needed by Miri and std. Thread naming depends on glibc-like assumptions. `syscall` can route to additional behavior outside this file, so changes to raw syscall numbering or varargs affect integration. `gnu_get_libc_version` is an intentional std-only fiction and should not leak to general user calls.

## Test and Build Signals
Signals include Linux-target Miri tests for 64-bit file aliases, epoll/eventfd, futex syscalls, `statx`, `mremap`, errno access, pthread names, and std startup. Build signals include successful resolution of Linux libc constants and imports from `linux_like` modules.
