# Research: sources/rust/src/tools/miri/tests/fail/extern_static_wrong_size.rs

## Purpose
This file is a core Miri failure regression named `extern_static_wrong_size`. It is intentionally written to trigger a specific Miri diagnostic: let _val = unsafe { environ }; //~ ERROR: /with a size of 1 bytes and alignment of 1 bytes, but Miri emulates it via an extern static shim with a size of [48] bytes and alignment of [48] bytes/

## Important APIs/Data Structures
Important APIs/data structures are unsafe Rust construct under test; functions/items include `main`; imports include the Rust prelude and APIs visible in `extern_static_wrong_size`. Compiletest directives: only-target: linux # we need a specific extern supported on this target; normalize-stderr-test: "[48] bytes" -> "N bytes"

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
