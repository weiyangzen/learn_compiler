# Research: sources/rust/src/tools/miri/tests/pass-dep/concurrency/freebsd-futex.rs

## Purpose

Platform-dependent Miri concurrency test for freebsd-futex.rs. It covers OS synchronization or thread lifecycle APIs that require target-specific shims and deterministic scheduling checks.

## Important APIs/Data Structures

- Shared/static state: `FUTEX`: `u32`; `FUTEX`: `u32`.
- Important local functions: `wait_wake`, `wake_nobody`, `wake_two_of_three`, `waiter`, `wake_dangling`, `wait_wrong_val`, `wait_relative_timeout`, `without_timespec`, `with_timespec`, `wait_absolute_timeout`, `main`.
- Uses `MaybeUninit` to build intentionally partial or low-level ABI inputs without immediate Rust initialization.
- libc APIs/constants referenced: `_umtx_op`, `UMTX_OP_WAKE_PRIVATE`, `c_void`, `timespec`, `UMTX_OP_WAIT_UINT_PRIVATE`, `ETIMEDOUT`, `EFAULT`, `_umtx_time`, `CLOCK_MONOTONIC`, `clock_gettime`, `UMTX_ABSTIME`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- It spawns Rust threads and uses joins, yields, or deliberate non-joins to exercise scheduling and cleanup behavior.
- The flow is a sequence of direct OS/libc calls with assertions after each return value, errno/status code, or side effect.
- Local functions visible in this file: `wait_wake`, `wake_nobody`, `wake_two_of_three`, `waiter`, `wake_dangling`, `wait_wrong_val`, `wait_relative_timeout`, `without_timespec`, `with_timespec`, `wait_absolute_timeout`, ...

## Dependencies

- Rust imports include `use std::mem::{self, MaybeUninit}`, `use std::ptr::{self, addr_of}`, `use std::sync::atomic::AtomicU32`, `use std::time::Instant`, `use std::{io, thread}`.
- Relies on platform-dependent Miri shims and target filters; behavior can differ by OS, descriptor model, or isolation mode.

## Integration Points

- Integrated as a target-gated pass-dep concurrency test; it validates interpreter support for OS thread and synchronization shims.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Uses `static mut` shared state; correctness depends on the modeled synchronization and the test harness controlling interleavings.
- Target gating is essential because OS APIs, errno values, and blocking semantics are not portable.
- Isolation is disabled for this test, so host interaction assumptions must remain narrow and deterministic.

## Test/Build Signals

- Compiletest directives: `//@only-target: freebsd`; `//@compile-flags: -Zmiri-deterministic-concurrency -Zmiri-disable-isolation`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert_eq!(`; `assert_eq!(`; `assert_eq!(io::Error::last_os_error().raw_os_error().unwrap(), libc::ETIMEDOUT);`; `assert_eq!(`; `assert!(woken_up_count == 2, "Expected 2 threads to wake up got: {woken_up_count}");`; `assert_eq!(`; ...
