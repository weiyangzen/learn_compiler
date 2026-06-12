# Research: sources/rust/library/std/src/sys/pal/unix/futex.rs

## Purpose
This file implements futex wait and wake primitives for Unix-like targets that support OS-level atomic waits.

## Important APIs and Data Structures
`Futex` and `SmallFutex` are atomic aliases over `u32`. Public APIs are target-specific `futex_wait`, `futex_wake`, and `futex_wake_all`. Implementations cover Linux/Android, FreeBSD, OpenBSD, DragonFly BSD, Emscripten atomics, and Fuchsia.

## Control Flow
On Linux/Android/FreeBSD, finite timeouts are converted to absolute monotonic times and waits retry on `EINTR`; `ETIMEDOUT` returns `false`. Wake functions request one or all waiters. Other targets use their native futex or umtx APIs, with some wake calls always returning `false` when the OS does not report wake counts. Fuchsia converts relative durations to absolute Zircon deadlines.

## Dependencies
The file depends on `crate::sync::atomic::Atomic`, `Duration`, `libc`, Unix `time::Timespec`, and Fuchsia ABI bindings where applicable.

## Integration Points
These primitives back higher-level synchronization on supported Unix-like targets. The `sync` module is disabled for the same set of targets because futex-based sync is used instead.

## Risks
Timeout semantics vary by OS: absolute versus relative deadlines, monotonic versus realtime clocks, and overflow-to-infinite behavior differ. Wake return values are unreliable on some platforms by design. Pointer casts from atomics to OS ABI pointers must match layout expectations.

## Test and Build Signals
No direct tests in this file. Validation comes from standard synchronization tests on each target OS.
