# Research: sources/rust/src/tools/miri/tests/pass-dep/concurrency/linux-futex.rs

## Purpose

Platform-dependent Miri concurrency test for linux-futex.rs. It covers OS synchronization or thread lifecycle APIs that require target-specific shims and deterministic scheduling checks.

## Important APIs/Data Structures

- Shared/static state: `FUTEX`: `i32`; `FUTEX`: `i32`; `FUTEX`: `AtomicI32`; `DATA`: `i32`; `WOKEN`: `AtomicI32`.
- Important local functions: `wake_nobody`, `wake_dangling`, `wait_wrong_val`, `wait_timeout`, `wait_absolute_timeout`, `wait_wake`, `wait_wake_bitset`, `concurrent_wait_wake`, `main`.
- Atomic operations used: `load`, `store`, `fetch_add`; orderings present: `Relaxed`, `SeqCst`.
- Uses `MaybeUninit` to build intentionally partial or low-level ABI inputs without immediate Rust initialization.
- libc APIs/constants referenced: `syscall`, `SYS_futex`, `FUTEX_WAKE`, `timespec`, `EFAULT`, `FUTEX_WAIT`, `EAGAIN`, `ETIMEDOUT`, `clock_gettime`, `CLOCK_MONOTONIC`, `FUTEX_WAIT_BITSET`, `FUTEX_WAKE_BITSET`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- It spawns Rust threads and uses joins, yields, or deliberate non-joins to exercise scheduling and cleanup behavior.
- The flow is a sequence of direct OS/libc calls with assertions after each return value, errno/status code, or side effect.
- Local functions visible in this file: `wake_nobody`, `wake_dangling`, `wait_wrong_val`, `wait_timeout`, `wait_absolute_timeout`, `wait_wake`, `wait_wake_bitset`, `concurrent_wait_wake`, `main`.

## Dependencies

- Rust imports include `use std::mem::MaybeUninit`, `use std::ptr::{self, addr_of}`, `use std::sync::atomic::{AtomicI32, Ordering}`, `use std::time::{Duration, Instant}`, `use std::{io, thread}`.
- Relies on platform-dependent Miri shims and target filters; behavior can differ by OS, descriptor model, or isolation mode.

## Integration Points

- Integrated as a target-gated pass-dep concurrency test; it validates interpreter support for OS thread and synchronization shims.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Uses `static mut` shared state; correctness depends on the modeled synchronization and the test harness controlling interleavings.
- Memory-order changes can silently alter the set of allowed executions, so any edit must be checked against the intended litmus outcome.
- Target gating is essential because OS APIs, errno values, and blocking semantics are not portable.
- Isolation is disabled for this test, so host interaction assumptions must remain narrow and deterministic.

## Test/Build Signals

- Compiletest directives: `//@only-target: linux android`; `//@compile-flags: -Zmiri-disable-isolation`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert_eq!(libc::syscall(libc::SYS_futex, addr_of!(futex), libc::FUTEX_WAKE, 1), 0);`; `assert_eq!(`; `assert_eq!(libc::syscall(libc::SYS_futex, addr_of!(futex), libc::FUTEX_WAKE, u32::MAX), 0);`; `assert_eq!(libc::syscall(libc::SYS_futex, ptr, libc::FUTEX_WAKE, 1), -1);`; `assert_eq!(io::Error::last_os_error().raw_os_error().unwrap(), libc::EFAULT);`; `assert_eq!(`; ...
