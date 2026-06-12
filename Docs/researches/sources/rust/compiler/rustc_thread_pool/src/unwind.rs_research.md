# Research: sources/rust/compiler/rustc_thread_pool/src/unwind.rs

## Purpose
This module centralizes panic-catching and panic-resuming helpers for the thread pool, plus an abort guard for code paths where an internal panic would violate scheduler invariants.

## Important APIs/Data Structures
`halt_unwinding` wraps `panic::catch_unwind(AssertUnwindSafe(func))` and returns `thread::Result<R>`.

`resume_unwinding` resumes a captured panic payload with `panic::resume_unwind`.

`AbortIfPanic` is a guard whose `Drop` implementation prints a diagnostic and aborts the process.

## Control Flow
Callers use `halt_unwinding` where user or callback panics should be captured and reported later. Captured payloads can be rethrown with `resume_unwinding`.

Critical scheduler paths instantiate `AbortIfPanic` and then `mem::forget` it after all non-panicking work completes. If unwinding reaches the guard, `Drop` aborts immediately.

## Dependencies
The file depends on `std::panic::{catch_unwind, resume_unwind, AssertUnwindSafe}`, `std::any::Any`, `std::thread`, and `std::process::abort`.

## Integration Points
`spawn/mod.rs` uses `AbortIfPanic` while turning closures into jobs and enqueueing them. `thread_pool/tests.rs::panic_thread_name` uses `halt_unwinding` to verify builder panic propagation.

Registry panic handling likely uses these helpers to isolate user panics from worker runtime code.

## Risks
`AssertUnwindSafe` asserts exception-safety at the API boundary; misuse can hide invariants broken by unwinding. `AbortIfPanic` is intentionally fatal and should only guard internal code that must not unwind.

## Test/Build Signals
The listed tests exercise `halt_unwinding` indirectly in thread-name panic handling and exercise panic propagation through spawn and install paths. Abort guard behavior is not directly unit-tested because it terminates the process.
