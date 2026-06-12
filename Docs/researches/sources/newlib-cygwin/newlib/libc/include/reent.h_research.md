# Research: sources/newlib-cygwin/newlib/libc/include/reent.h

## Purpose
This header declares Newlib's reentrant system-call wrapper interface, where each function receives an explicit `struct _reent *` state object.

## Important APIs/data structures
It forward-declares filesystem/time-related structs and declares `_close_r`, `_execve_r`, `_fcntl_r`, `_fork_r`, `_fstat_r`, `_getpid_r`, `_isatty_r`, `_kill_r`, `_link_r`, `_lseek_r`, `_mkdir_r`, `_open_r`, `_read_r`, `_rename_r`, `_sbrk_r`, `_stat_r`, `_times_r`, `_unlink_r`, `_wait_r`, `_write_r`, `_getentropy_r`, `_gettimeofday_r`, and 64-bit file variants. It maps `stat64` to `stat` when appropriate.

## Control flow
The header conditionally exposes 64-bit file APIs based on large-file and target macros. It otherwise consists of declarations within standard C linkage.

## Dependencies
It includes `<sys/reent.h>`, `<sys/_types.h>`, and `<stddef.h>`.

## Integration points
Newlib libc functions call these wrappers to route errno and per-thread state through `_reent`. Board support packages and OS ports provide the backing system calls.

## Risks
Prototype mismatches between wrappers and platform syscalls cause link or runtime failures. Incorrect `_reent` propagation breaks errno isolation and thread safety.

## Test/build signals
Port builds should link all required `_foo_r` symbols. File I/O, process, time, entropy, and heap-growth tests should validate that errors are stored in the provided reentrancy context.
