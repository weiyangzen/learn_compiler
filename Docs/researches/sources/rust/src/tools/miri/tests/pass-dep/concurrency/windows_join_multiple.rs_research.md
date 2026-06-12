# Research: sources/rust/src/tools/miri/tests/pass-dep/concurrency/windows_join_multiple.rs

## Purpose

Platform-dependent Miri concurrency test for windows_join_multiple.rs. It covers OS synchronization or thread lifecycle APIs that require target-specific shims and deterministic scheduling checks.

## Important APIs/Data Structures

- Shared/static state: `FLAG`: `AtomicBool`.
- Data types declared here: `UnsafeSendWrapper`.
- Important local functions: `main`.
- Atomic operations used: `load`, `store`; orderings present: `Relaxed`.
- Windows APIs are imported through `windows_sys` for raw handle waiting, close, or one-time initialization coverage.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- It spawns Rust threads and uses joins, yields, or deliberate non-joins to exercise scheduling and cleanup behavior.
- The flow is a sequence of direct OS/libc calls with assertions after each return value, errno/status code, or side effect.
- Local functions visible in this file: `main`.

## Dependencies

- Rust imports include `use std::os::windows::io::IntoRawHandle`, `use std::sync::atomic::{AtomicBool, Ordering}`, `use std::thread`, `use windows_sys::Win32::Foundation::{HANDLE, WAIT_OBJECT_0}`, `use windows_sys::Win32::System::Threading::{INFINITE, WaitForSingleObject}`.
- Relies on platform-dependent Miri shims and target filters; behavior can differ by OS, descriptor model, or isolation mode.

## Integration Points

- Integrated as a target-gated pass-dep concurrency test; it validates interpreter support for OS thread and synchronization shims.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Memory-order changes can silently alter the set of allowed executions, so any edit must be checked against the intended litmus outcome.
- Target gating is essential because OS APIs, errno values, and blocking semantics are not portable.

## Test/Build Signals

- Compiletest directives: `//@only-target: windows # Uses win32 api functions`; `//@compile-flags: -Zmiri-deterministic-concurrency`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert_eq!(WaitForSingleObject(blocker.0, INFINITE), WAIT_OBJECT_0);`.
