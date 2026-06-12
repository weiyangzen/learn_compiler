# Research: sources/rust/library/std/src/sys/pal/unix/linux/pidfd.rs

## Purpose
This file implements a Linux `pidfd` wrapper used for race-resistant process signaling and waiting.

## Important APIs and Data Structures
`PidFd(FileDesc)` wraps an owned file descriptor. Important methods include `kill`, `current_process`, `pid`, `send_signal`, `send_process_group_signal`, `wait`, and `try_wait`. It implements `AsInner`, `IntoInner`, `FromInner`, `FromRawFd`, and `IntoRawFd`.

## Control Flow
`current_process` opens a pidfd for the current process using `pidfd_open`. `pid` first tries `PIDFD_GET_INFO`, then falls back to a weak `pidfd_getpid` helper if the ioctl is unsupported. `waitid` calls `waitid(P_PIDFD, ...)`, handles `ECHILD` by attempting a newer `PIDFD_INFO_EXIT` query for already reaped children, and returns `None` for nonblocking no-status cases. Signal functions call `pidfd_send_signal`, optionally with process-group flags.

## Dependencies
The file depends on `libc`, `FileDesc`, fd conversion traits, process `ExitStatus`, `crate::sys::cvt`, and Unix weak linkage for optional libc helpers.

## Integration Points
Linux process spawning and `std::os::linux::process` extension traits use this wrapper to expose pidfd-backed child handles.

## Risks
The implementation tracks kernel feature growth across multiple versions. Unsupported ioctls must fall back cleanly. Waiting a reaped child depends on kernel 6.15 behavior when available. Raw syscalls and ioctl structures must match libc/kernel headers.

## Test and Build Signals
`pidfd/tests.rs` exercises pidfd creation, close-on-exec, pid lookup, kill, wait, try_wait, and older-kernel fallback behavior.
