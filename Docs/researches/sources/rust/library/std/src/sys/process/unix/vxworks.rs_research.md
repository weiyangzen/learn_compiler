# Research: sources/rust/library/std/src/sys/process/unix/vxworks.rs

## Purpose
Implements process support for VxWorks using RTP spawning instead of the usual Unix fork/exec model.

## Important APIs and Data Structures
Extends common `Command` with VxWorks `spawn` and `exec`. Defines `Process { pid: RTP_ID, status }`, `ExitStatus(c_int)`, and `ExitStatusError(NonZero<c_int>)`.

## Control Flow
`spawn` captures env, rejects NULs and chroot, sets up stdio, temporarily duplicates child stdio onto process stdio fds, applies cwd, ignores pre-exec closures, locks environment access, computes stack size from `RUST_MIN_STACK`, and calls `libc::rtpSpawn`. It then restores original stdio fds manually and returns a `Process` on success. `exec` spawns and waits, then exits current process with zero.

## Dependencies
Uses VxWorks libc APIs `rtpSpawn`, `rand`-style RTP types, `dup`, `dup2`, `waitpid`, signals, and stack-size constants. It also depends on common Unix command and stdio helpers.

## Integration Points
Selected by `unix/mod.rs` for `target_os = "vxworks"`.

## Risks
Temporary mutation of process-wide stdio around `rtpSpawn` is sensitive to errors and concurrency. Pre-exec closures are ignored. Chroot is explicitly unsupported. Some exit-status methods are approximate: core dumps and continued state are not implemented.

## Test and Build Signals
No local tests in this file. Common Unix tests may exercise portions on supported VxWorks test environments, while cfg compilation validates API shape.
