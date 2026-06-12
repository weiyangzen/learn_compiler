# Research: sources/rust/src/tools/miri/tests/pass-dep/concurrency/apple-futex.rs

## Purpose

Platform-dependent Miri concurrency test for apple-futex.rs. It covers OS synchronization or thread lifecycle APIs that require target-specific shims and deterministic scheduling checks.

## Important APIs/Data Structures

- Shared/static state: `FUTEX`: `i32`.
- Important local functions: `wake_nobody`, `wake_dangling`, `wait_wrong_val`, `wait_timeout`, `wait_absolute_timeout`, `wait_wake`, `wait_wake_multiple`, `param_mismatch`, `main`.
- libc APIs/constants referenced: `os_sync_wake_by_address_any`, `OS_SYNC_WAKE_BY_ADDRESS_NONE`, `ENOENT`, `os_sync_wait_on_address`, `OS_SYNC_WAIT_ON_ADDRESS_NONE`, `os_sync_wait_on_address_with_timeout`, `OS_CLOCK_MACH_ABSOLUTE_TIME`, `ETIMEDOUT`, `mach_absolute_time`, `os_sync_wait_on_address_with_deadline`, `os_sync_wake_by_address_all`, `OS_SYNC_WAIT_ON_ADDRESS_SHARED`, `EINVAL`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- It spawns Rust threads and uses joins, yields, or deliberate non-joins to exercise scheduling and cleanup behavior.
- The flow is a sequence of direct OS/libc calls with assertions after each return value, errno/status code, or side effect.
- Local functions visible in this file: `wake_nobody`, `wake_dangling`, `wait_wrong_val`, `wait_timeout`, `wait_absolute_timeout`, `wait_wake`, `wait_wake_multiple`, `param_mismatch`, `main`.

## Dependencies

- Rust imports include `use std::time::{Duration, Instant}`, `use std::{io, ptr, thread}`.
- Relies on platform-dependent Miri shims and target filters; behavior can differ by OS, descriptor model, or isolation mode.

## Integration Points

- Integrated as a target-gated pass-dep concurrency test; it validates interpreter support for OS thread and synchronization shims.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Uses `static mut` shared state; correctness depends on the modeled synchronization and the test harness controlling interleavings.
- Target gating is essential because OS APIs, errno values, and blocking semantics are not portable.

## Test/Build Signals

- Compiletest directives: `//@only-target: darwin`; `//@compile-flags: -Zmiri-deterministic-concurrency`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert_eq!(`; `assert_eq!(io::Error::last_os_error().raw_os_error().unwrap(), libc::ENOENT);`; `assert_eq!(`; `assert_eq!(io::Error::last_os_error().raw_os_error().unwrap(), libc::ENOENT);`; `assert_eq!(`; `assert_eq!(`; ...
