# Research: sources/rust/library/std/src/os/unix/process.rs

## Purpose
This file exposes Unix-specific extensions for `std::process`, including command setup before `exec`, raw wait-status inspection, process group signaling, raw file descriptor interop for stdio and child pipes, and `parent_id()`.

## Important APIs/Data Structures
`CommandExt` adds `uid`, `gid`, `groups`, unsafe `pre_exec`/deprecated `before_exec`, `exec`, `arg0`, `process_group`, unstable `chroot`, and unstable `setsid`. `ExitStatusExt` maps raw Unix wait statuses to `ExitStatus` and `ExitStatusError`. `ChildExt` exposes unstable `send_signal`, `send_process_group_signal`, and `kill_process_group`. The file also implements `FromRawFd`, `AsRawFd`, `IntoRawFd`, `AsFd`, and `From<OwnedFd>` conversions for `Stdio` and child stream types.

## Control Flow
Public extension methods are thin delegates to `process::Command` or child internals through `AsInner`, `AsInnerMut`, `FromInner`, and `IntoInner`. `exec` directly asks the sys command to replace the current process with inherited stdio. `ExitStatusExt` forwards wait-status decoding to the platform `sys::process` representation. Owned descriptor conversions wrap or unwrap `sys::fd::FileDesc` and `sys::process::ChildPipe`.

## Dependencies
The implementation depends on `crate::os::unix::io`, `crate::sys::process`, `crate::sys::fd`, libc signal constants for process group kill, and target-specific integer aliases for user and group IDs.

## Integration Points
It is the Unix platform surface for `std::process`, bridging stable `std` types to fork/exec, wait status, process groups, and Unix file descriptor ownership.

## Risks
`pre_exec` runs after `fork` in an async-signal-safety constrained child context; allocation, locking, and environment access are dangerous. `exec` may leave the current process partially mutated on error. Raw FD conversions can leak, double-close, or violate pipe/CLOEXEC assumptions if callers provide invalid descriptors.

## Test/Build Signals
Coverage normally comes from Unix `std::process` tests, doc tests for examples, and target builds over Unix variants. ESP-IDF has a special unsupported branch for process group kill.
