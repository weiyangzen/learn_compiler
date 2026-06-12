# Research: sources/rust/src/tools/miri/tests/fail-dep/libc/unsupported_incomplete_function.rs

## Purpose
This file is a fail-dep libc regression named `unsupported_incomplete_function`. It is intentionally written to trigger a specific Miri diagnostic: //~^ ERROR: unsupported operation: can't call foreign function `signal`

## Important APIs/Data Structures
Important APIs/data structures are libc or OS resource API; functions/items include `main`; imports include the Rust prelude and APIs visible in `unsupported_incomplete_function`. Compiletest directives: ignore-target: windows # No `libc: #signal` on Windows; normalize-stderr-test: "OS `.*`" -> "$$OS"

## Control Flow
Execution is deliberately small and direct: set up the unsafe value or platform resource, perform the operation under test, and let Miri stop at the annotated failure. When threads are used, deterministic scheduling directives make the interleaving reproducible.

## Dependencies
Depends on Rust standard/core APIs plus any platform crate APIs named in imports, most commonly `libc`, atomics, threads, allocator APIs, raw pointers, or compiletest-only target flags. The file is otherwise self-contained within the listed source.

## Integration Points
Integrated by Miri libc shims and isolation/concurrency models. The `//@` directives and inline `ERROR` annotations tell the Miri test harness which targets, revisions, flags, and diagnostics are expected.

## Risks
The test is sensitive to diagnostic wording, scheduler behavior, target availability, and aliasing/provenance model changes. Over-broad changes could make the program fail earlier for a different reason, reducing the value of the regression.

## Test/Build Signals
A passing signal is a compiletest failure at the annotated line with the expected Miri message, under each requested revision or target filter. Build failures before reaching the annotated operation are not useful signals for this file.
