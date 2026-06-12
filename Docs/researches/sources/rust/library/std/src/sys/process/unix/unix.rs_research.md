# Research: sources/rust/library/std/src/sys/process/unix/unix.rs

## Purpose
Implements the main Unix process backend for fork/exec and eligible `posix_spawn` targets. It covers spawning, exec replacement, pidfd support on Linux, waiting, signaling, and Unix wait-status interpretation.

## Important APIs and Data Structures
Extends `Command` with `spawn`, `exec`, fork/exec helpers, `posix_spawn`, and Linux pidfd send/receive helpers. Defines `Process { pid, status, pidfd? }`, `ExitStatus(c_int)`, and `ExitStatusError(NonZero<c_int>)`.

## Control Flow
`spawn` captures environment, rejects NULs, sets up stdio, tries `posix_spawn`, then falls back to fork/exec. The fallback creates a close-on-exec error channel, locks environment access, forks, runs child setup in `do_exec`, and reports exec errors atomically to the parent. `do_exec` performs fd duplication, credentials/groups, chroot/cwd, process group/session setup, SIGPIPE reset policy, pre-exec callbacks, temporary env replacement, and `execvp`. `posix_spawn` is used only when requested features can be represented through file actions and attrs.

## Dependencies
Uses libc fork, exec, wait, signal, posix_spawn, and wait macros. Linux support integrates `PidFd`, weak `pidfd_spawnp`, SCM_RIGHTS fd passing, and pidfd wait/signal paths.

## Integration Points
Selected by `unix/mod.rs` for most Unix targets. Consumes `common.rs` command state and exposes process/wait status to the public facade.

## Risks
Child-after-fork code must avoid allocation and non-async-signal-safe behavior. `posix_spawn` eligibility is subtle: env PATH changes, pre-exec closures, credentials, groups, chroot, relative cwd handling, and pidfd availability can force fallback. Linux pidfd probing caches support state and must handle kernel/libc variance.

## Test and Build Signals
Local tests cover display strings and panic isolation after fork. Common tests cover process masks, groups, setsid, and exit code assumptions. Build cfgs cover many Unix variants, Apple tv/watch fork restrictions, QNX retry behavior, and Linux pidfd extension APIs.
