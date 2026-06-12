# Research: sources/rust/src/tools/miri/tests/fail/both_borrows/illegal_write_despite_exposed1.rs

## Purpose
This file is a borrow-model UB regression named `illegal_write_despite_exposed1`. It is intentionally written to trigger a specific Miri diagnostic: //~[stack]^ ERROR: /read access .* tag does not exist in the borrow stack/

## Important APIs/Data Structures
Important APIs/data structures are raw/reference aliasing operations; functions/items include `main`; imports include the Rust prelude and APIs visible in `illegal_write_despite_exposed1`. Compiletest directives: revisions: stack tree; compile-flags: -Zmiri-permissive-provenance; [tree]compile-flags: -Zmiri-tree-borrows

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
