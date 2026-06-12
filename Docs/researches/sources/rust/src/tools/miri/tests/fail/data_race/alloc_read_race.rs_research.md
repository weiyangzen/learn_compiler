# Research: sources/rust/src/tools/miri/tests/fail/data_race/alloc_read_race.rs

## Purpose
This file is a data-race regression named `alloc_read_race`. It is intentionally written to trigger a specific Miri diagnostic: *pointer.load(Ordering::Relaxed) //~ ERROR: Data race detected between (1) creating a new allocation on thread `unnamed-1` and (2) non-atomic read on thread `unnamed-2`

## Important APIs/Data Structures
Important APIs/data structures are threads, atomics, and non-atomic memory access; functions/items include `main`; imports include `use std::mem::MaybeUninit`, `use std::ptr::null_mut`, `use std::sync::atomic::{AtomicPtr, Ordering}`, `use std::thread::spawn`. Compiletest directives: compile-flags: -Zmiri-deterministic-concurrency -Zmiri-disable-stacked-borrows

## Control Flow
Execution is deliberately small and direct: set up the unsafe value or platform resource, perform the operation under test, and let Miri stop at the annotated failure. When threads are used, deterministic scheduling directives make the interleaving reproducible.

## Dependencies
Depends on Rust standard/core APIs plus any platform crate APIs named in imports, most commonly `libc`, atomics, threads, allocator APIs, raw pointers, or compiletest-only target flags. The file is otherwise self-contained within the listed source.

## Integration Points
Integrated by Miri data-race detector and scheduler. The `//@` directives and inline `ERROR` annotations tell the Miri test harness which targets, revisions, flags, and diagnostics are expected.

## Risks
The test is sensitive to diagnostic wording, scheduler behavior, target availability, and aliasing/provenance model changes. Over-broad changes could make the program fail earlier for a different reason, reducing the value of the regression.

## Test/Build Signals
A passing signal is a compiletest failure at the annotated line with the expected Miri message, under each requested revision or target filter. Build failures before reaching the annotated operation are not useful signals for this file.
