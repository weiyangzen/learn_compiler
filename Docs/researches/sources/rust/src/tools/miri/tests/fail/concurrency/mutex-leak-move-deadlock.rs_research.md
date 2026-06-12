# Research: sources/rust/src/tools/miri/tests/fail/concurrency/mutex-leak-move-deadlock.rs

## Purpose
This file is a core Miri failure regression named `mutex-leak-move-deadlock`. It is intentionally written to trigger a specific Miri diagnostic: the expected failure is encoded by compiletest annotations or by the file category.

## Important APIs/Data Structures
Important APIs/data structures are unsafe Rust construct under test; functions/items include `main`; imports include `use std::mem`, `use std::sync::Mutex`. Compiletest directives: error-in-other-file: deadlock; normalize-stderr-test: "src/sys/.*\.rs" -> "$$FILE"; normalize-stderr-test: "LL \| .*" -> "LL | $$CODE"; normalize-stderr-test: "\| +\^+" -> "| ^"; normalize-stderr-test: "\n *= note:.*" -> ""; normalize-stderr-test: "\n *\d+:.*\n *at .*" -> ""; normalize-stderr-test: "a thread got stuck here" -> "thread `main` got stuck here"; normalize-stderr-test: "a thread deadlocked" -> "the evaluated program deadlocked"

## Control Flow
Execution is deliberately small and direct: set up the unsafe value or platform resource, perform the operation under test, and let Miri stop at the annotated failure. When threads are used, deterministic scheduling directives make the interleaving reproducible.

## Dependencies
Depends on Rust standard/core APIs plus any platform crate APIs named in imports, most commonly `libc`, atomics, threads, allocator APIs, raw pointers, or compiletest-only target flags. The file is otherwise self-contained within the listed source.

## Integration Points
Integrated by Miri interpreter UB diagnostics. The `//@` directives and inline `ERROR` annotations tell the Miri test harness which targets, revisions, flags, and diagnostics are expected.

## Risks
The test is sensitive to diagnostic wording, scheduler behavior, target availability, and aliasing/provenance model changes. Over-broad changes could make the program fail earlier for a different reason, reducing the value of the regression.

## Test/Build Signals
A passing signal is a compiletest failure at the annotated line with the expected Miri message, under each requested revision or target filter. Build failures before reaching the annotated operation are not useful signals for this file.
