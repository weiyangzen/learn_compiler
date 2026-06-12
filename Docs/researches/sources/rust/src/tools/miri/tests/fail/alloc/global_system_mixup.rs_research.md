# Research: sources/rust/src/tools/miri/tests/fail/alloc/global_system_mixup.rs

## Purpose
This file is a allocation UB regression named `global_system_mixup`. It is intentionally written to trigger a specific Miri diagnostic: the expected failure is encoded by compiletest annotations or by the file category.

## Important APIs/Data Structures
Important APIs/data structures are Rust allocator or system allocator API; functions/items include `main`; imports include `use std::alloc::{Allocator, Global, Layout, System}`. Compiletest directives: error-in-other-file: /deallocating .*, which is Rust heap memory, using .* heap deallocation operation/; normalize-stderr-test: "using [A-Za-z]+ heap deallocation operation" -> "using PLATFORM heap deallocation operation"; normalize-stderr-test: "\| +\^+" -> "| ^"; normalize-stderr-test: "unsafe \{ libc::free\([^()]*\) \}|unsafe \{ HeapFree\([^}]*\};" -> "FREE();"; normalize-stderr-test: "alloc::[A-Za-z]+::" -> "alloc::PLATFORM::"; normalize-stderr-test: "alloc/[A-Za-z]+.rs" -> "alloc/PLATFORM.rs"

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
