# Research: sources/rust/src/tools/miri/tests/fail/data_race/mixed_size_read_read_write.rs

## Purpose
This file is a data-race regression named `mixed_size_read_read_write`. It is intentionally written to trigger a specific Miri diagnostic: //~[match_first_load]^ ERROR: Race condition detected between (1) multiple differently-sized atomic loads, including one load on thread `unnamed-1` and (2) 2-byte atomic store on thread `unnamed-3`

## Important APIs/Data Structures
Important APIs/data structures are threads, atomics, and non-atomic memory access; functions/items include `convert`, `main`; imports include `use std::sync::atomic::{AtomicU8, AtomicU16, Ordering}`, `use std::thread`. Compiletest directives: compile-flags:-Zmiri-deterministic-concurrency; revisions: match_first_load match_second_load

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
