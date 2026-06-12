# Research: sources/rust/src/tools/miri/tests/fail/alloc/deallocate-bad-alignment.rs

## Purpose
This file is a allocation UB regression named `deallocate-bad-alignment`. It is intentionally written to trigger a specific Miri diagnostic: dealloc(x, Layout::from_size_align_unchecked(1, 2)); //~ERROR: has size 1 and alignment 1, but gave size 1 and alignment 2

## Important APIs/Data Structures
Important APIs/data structures are Rust allocator or system allocator API; functions/items include `main`; imports include `use std::alloc::{Layout, alloc, dealloc}`. Compiletest directives: No explicit compiletest directives are present.

## Control Flow
Execution is deliberately small and direct: set up the unsafe value or platform resource, perform the operation under test, and let Miri stop at the annotated failure. When threads are used, deterministic scheduling directives make the interleaving reproducible.

## Dependencies
Depends on Rust standard/core APIs plus any platform crate APIs named in imports, most commonly `libc`, atomics, threads, allocator APIs, raw pointers, or compiletest-only target flags. The file is otherwise self-contained within the listed source.

## Integration Points
Integrated by Miri allocation/deallocation checker. The `//@` directives and inline `ERROR` annotations tell the Miri test harness which targets, revisions, flags, and diagnostics are expected.

## Risks
The test is sensitive to diagnostic wording, scheduler behavior, target availability, and aliasing/provenance model changes. Over-broad changes could make the program fail earlier for a different reason, reducing the value of the regression.

## Test/Build Signals
A passing signal is a compiletest failure at the annotated line with the expected Miri message, under each requested revision or target filter. Build failures before reaching the annotated operation are not useful signals for this file.
