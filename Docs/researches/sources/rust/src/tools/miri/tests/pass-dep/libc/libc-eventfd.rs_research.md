# Research: sources/rust/src/tools/miri/tests/pass-dep/libc/libc-eventfd.rs

## Purpose

Platform-dependent libc pass test for libc-eventfd.rs. It exercises Miri libc shims for filesystem, descriptor, environment, memory, random, or blocking-I/O behavior.

## Important APIs/Data Structures

- Shared/static state: `VAL`: `u8`.
- Important local functions: `main`, `read_bytes`, `write_bytes`, `test_read_write`, `test_race`, `test_syscall`, `test_blocking_read`, `test_blocking_write`, `test_two_threads_blocked_on_eventfd`.
- libc APIs/constants referenced: `read`, `write`, `c_void`, `EFD_NONBLOCK`, `EFD_CLOEXEC`, `eventfd`, `EAGAIN`, `EINVAL`, `c_uint`, `c_int`, `syscall`, `SYS_eventfd2`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- It spawns Rust threads and uses joins, yields, or deliberate non-joins to exercise scheduling and cleanup behavior.
- The flow is a sequence of direct OS/libc calls with assertions after each return value, errno/status code, or side effect.
- Local functions visible in this file: `main`, `read_bytes`, `write_bytes`, `test_read_write`, `test_race`, `test_syscall`, `test_blocking_read`, `test_blocking_write`, `test_two_threads_blocked_on_eventfd`.

## Dependencies

- Rust imports include `use std::{io, thread}`.
- Relies on platform-dependent Miri shims and target filters; behavior can differ by OS, descriptor model, or isolation mode.

## Integration Points

- Integrated as a pass-dep libc test; it checks Miri behavior against libc-like return values, errno, file descriptors, and filesystem state.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Uses `static mut` shared state; correctness depends on the modeled synchronization and the test harness controlling interleavings.
- Target gating is essential because OS APIs, errno values, and blocking semantics are not portable.

## Test/Build Signals

- Compiletest directives: `//@only-target: linux android illumos`; `//@compile-flags: -Zmiri-deterministic-concurrency`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert_eq!(res, 8);`; `assert_eq!(res, 8);`; `assert_eq!(res, 8);`; `assert_eq!(u64::from_ne_bytes(buf), 1);`; `assert_eq!(err.raw_os_error(), Some(libc::EAGAIN));`; `assert_eq!(err.raw_os_error(), Some(libc::EINVAL));`; ...
