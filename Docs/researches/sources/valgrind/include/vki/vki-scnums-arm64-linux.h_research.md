# Research: sources/valgrind/include/vki/vki-scnums-arm64-linux.h

## Purpose

`vki-scnums-arm64-linux.h` defines ARM64 Linux syscall numbers for Valgrind. It mirrors the arm64 use of the asm-generic syscall table and provides aliases that map `__NR3264_*` shared entries to native 64-bit syscall names.

## Important APIs and Data Structures

- The table starts with asm-generic entries such as `__NR_io_setup`, `__NR_io_destroy`, xattr calls, `__NR_getcwd`, `__NR_eventfd2`, `__NR_epoll_create1`, `__NR_dup`, `__NR_dup3`, `__NR_ioctl`, `__NR_openat`, `__NR_close`, `__NR_read`, and `__NR_write`.
- Process, signal, timer, and scheduling entries include `__NR_exit`, `__NR_exit_group`, `__NR_waitid`, `__NR_futex`, `__NR_nanosleep`, `__NR_timer_create`, `__NR_clock_gettime`, `__NR_rt_sigaction`, `__NR_rt_sigprocmask`, and scheduler syscalls.
- Generic `__NR3264_*` entries cover fcntl, statfs, truncate, lseek, sendfile, fstatat, fstat, mmap, and fadvise variants.
- Alias macros map native 64-bit names such as `__NR_fcntl`, `__NR_statfs`, `__NR_fstatfs`, `__NR_truncate`, `__NR_lseek`, `__NR_sendfile`, `__NR_newfstatat`, `__NR_fstat`, `__NR_mmap`, and `__NR_fadvise64` to the `__NR3264_*` values.
- No data structures are declared.

## Control Flow

The header is guarded by `__VKI_SCNUMS_ARM64_LINUX_H` and contains only macro definitions. Commented kernel conditional blocks are flattened for Valgrind's native arm64 use, so the active path maps the 3264 aliases to 64-bit syscall names.

## Dependencies

The values come from the arm64 Linux UAPI inclusion of asm-generic unistd definitions. Consumers must use this table for native ARM64 Linux, not 32-bit ARM compat mode.

## Integration Points

Valgrind's ARM64 syscall dispatcher uses these constants to select wrappers and decode arguments for generic Linux syscalls, signal handling, memory management, file operations, timers, futexes, scheduler calls, and the native aliases around shared 32/64 syscall entries.

## Risks

The `__NR3264_*` alias layer is easy to mishandle. If a consumer expects 32-bit compat names or fails to use the native aliases, syscall wrappers can be missing or misrouted. ARM64's table is asm-generic-based, but that does not make it interchangeable with every asm-generic architecture.

## Test and Build Signals

Build signals include successful ARM64 target compilation and complete references for aliased syscall names. Runtime signals include syscall dispatch tests for open/read/write, signal actions, mmap, stat/fstatat aliases, timers, futexes, and newer asm-generic syscalls.
