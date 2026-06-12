# Research: sources/rust/src/tools/miri/tests/fail/both_borrows/retag_data_race_write.rs

## Purpose
This file is a borrow-model UB regression named `retag_data_race_write`. It is intentionally written to trigger a specific Miri diagnostic: *p = 5; //~ ERROR: /Data race detected between \(1\) retag (read|write) on thread `unnamed-[0-9]+` and \(2\) non-atomic write on thread `unnamed-[0-9]+`/

## Important APIs/Data Structures
Important APIs/data structures are raw/reference aliasing operations; functions/items include `thread_1`, `thread_2`, `main`; imports include the Rust prelude and APIs visible in `retag_data_race_write`. Compiletest directives: revisions: stack tree; compile-flags: -Zmiri-deterministic-concurrency; [tree]compile-flags: -Zmiri-tree-borrows

## Control Flow
Execution is deliberately small and direct: set up the unsafe value or platform resource, perform the operation under test, and let Miri stop at the annotated failure. When threads are used, deterministic scheduling directives make the interleaving reproducible.

## Dependencies
Depends on Rust standard/core APIs plus any platform crate APIs named in imports, most commonly `libc`, atomics, threads, allocator APIs, raw pointers, or compiletest-only target flags. The file is otherwise self-contained within the listed source.

## Integration Points
Integrated by Stacked Borrows and Tree Borrows engines. The `//@` directives and inline `ERROR` annotations tell the Miri test harness which targets, revisions, flags, and diagnostics are expected.

## Risks
The test is sensitive to diagnostic wording, scheduler behavior, target availability, and aliasing/provenance model changes. Over-broad changes could make the program fail earlier for a different reason, reducing the value of the regression.

## Test/Build Signals
A passing signal is a compiletest failure at the annotated line with the expected Miri message, under each requested revision or target filter. Build failures before reaching the annotated operation are not useful signals for this file.
