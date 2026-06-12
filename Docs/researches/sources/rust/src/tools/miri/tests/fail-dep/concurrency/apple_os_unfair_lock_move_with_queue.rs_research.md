# Research: sources/rust/src/tools/miri/tests/fail-dep/concurrency/apple_os_unfair_lock_move_with_queue.rs

## Purpose
This file is a fail-dep concurrency regression named `apple_os_unfair_lock_move_with_queue`. It is intentionally written to trigger a specific Miri diagnostic: let _val = atomic_ref.load(Ordering::Relaxed); //~ERROR: read of `os_unfair_lock` is forbidden while the queue is non-empty

## Important APIs/Data Structures
Important APIs/data structures are platform or libc thread primitive; functions/items include `main`; imports include `use std::cell::SyncUnsafeCell`, `use std::sync::atomic::*`, `use std::thread`. Compiletest directives: only-target: darwin; compile-flags: -Zmiri-fixed-schedule

## Control Flow
Execution is deliberately small and direct: set up the unsafe value or platform resource, perform the operation under test, and let Miri stop at the annotated failure. When threads are used, deterministic scheduling directives make the interleaving reproducible.

## Dependencies
Depends on Rust standard/core APIs plus any platform crate APIs named in imports, most commonly `libc`, atomics, threads, allocator APIs, raw pointers, or compiletest-only target flags. The file is otherwise self-contained within the listed source.

## Integration Points
Integrated by Miri concurrency and synchronization shims. The `//@` directives and inline `ERROR` annotations tell the Miri test harness which targets, revisions, flags, and diagnostics are expected.

## Risks
The test is sensitive to diagnostic wording, scheduler behavior, target availability, and aliasing/provenance model changes. Over-broad changes could make the program fail earlier for a different reason, reducing the value of the regression.

## Test/Build Signals
A passing signal is a compiletest failure at the annotated line with the expected Miri message, under each requested revision or target filter. Build failures before reaching the annotated operation are not useful signals for this file.
