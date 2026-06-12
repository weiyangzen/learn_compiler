# Research: sources/rust/src/tools/miri/tests/pass-dep/concurrency/apple-os-unfair-lock.rs

## Purpose

Platform-dependent Miri concurrency test for apple-os-unfair-lock.rs. It covers OS synchronization or thread lifecycle APIs that require target-specific shims and deterministic scheduling checks.

## Important APIs/Data Structures

- Important local functions: `main`.
- libc APIs/constants referenced: `OS_UNFAIR_LOCK_INIT`, `os_unfair_lock_lock`, `os_unfair_lock_assert_owner`, `os_unfair_lock_trylock`, `os_unfair_lock_unlock`, `os_unfair_lock_assert_not_owner`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- The flow is a sequence of direct OS/libc calls with assertions after each return value, errno/status code, or side effect.
- Local functions visible in this file: `main`.

## Dependencies

- Rust imports include `use std::cell::UnsafeCell`.
- Relies on platform-dependent Miri shims and target filters; behavior can differ by OS, descriptor model, or isolation mode.

## Integration Points

- Integrated as a target-gated pass-dep concurrency test; it validates interpreter support for OS thread and synchronization shims.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Target gating is essential because OS APIs, errno values, and blocking semantics are not portable.

## Test/Build Signals

- Compiletest directives: `//@only-target: darwin`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert!(!libc::os_unfair_lock_trylock(lock.get()));`; `assert!(unsafe { libc::os_unfair_lock_trylock(lock.get()) });`; `assert!(!unsafe { libc::os_unfair_lock_trylock(lock.get()) });`.
