# Research: sources/rust/src/tools/miri/tests/pass-dep/concurrency/windows_init_once.rs

## Purpose

Platform-dependent Miri concurrency test for windows_init_once.rs. It covers OS synchronization or thread lifecycle APIs that require target-specific shims and deterministic scheduling checks.

## Important APIs/Data Structures

- Data types declared here: `SendPtr`.
- Important local functions: `single_thread`, `block_until_complete`, `retry_on_fail`, `no_data_race_after_complete`, `main`.
- Windows APIs are imported through `windows_sys` for raw handle waiting, close, or one-time initialization coverage.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- It spawns Rust threads and uses joins, yields, or deliberate non-joins to exercise scheduling and cleanup behavior.
- The flow is a sequence of direct OS/libc calls with assertions after each return value, errno/status code, or side effect.
- Local functions visible in this file: `single_thread`, `block_until_complete`, `retry_on_fail`, `no_data_race_after_complete`, `main`.

## Dependencies

- Rust imports include `use std::ptr::null_mut`, `use std::thread`, `use windows_sys::Win32::Foundation::{FALSE, TRUE}`, `use windows_sys::Win32::System::Threading::{`.
- Relies on platform-dependent Miri shims and target filters; behavior can differ by OS, descriptor model, or isolation mode.

## Integration Points

- Integrated as a target-gated pass-dep concurrency test; it validates interpreter support for OS thread and synchronization shims.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Target gating is essential because OS APIs, errno values, and blocking semantics are not portable.

## Test/Build Signals

- Compiletest directives: `//@only-target: windows # Uses win32 api functions`; `//@compile-flags: -Zmiri-deterministic-concurrency`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/pass-dep/concurrency/windows_init_once.stdout`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert_eq!(InitOnceBeginInitialize(&mut init_once, 0, &mut pending, null_mut()), TRUE);`; `assert_eq!(pending, TRUE);`; `assert_eq!(InitOnceComplete(&mut init_once, 0, null_mut()), TRUE);`; `assert_eq!(InitOnceBeginInitialize(&mut init_once, 0, &mut pending, null_mut()), TRUE);`; `assert_eq!(pending, FALSE);`; `assert_eq!(InitOnceBeginInitialize(&mut init_once, 0, &mut pending, null_mut()), TRUE);`; ...
