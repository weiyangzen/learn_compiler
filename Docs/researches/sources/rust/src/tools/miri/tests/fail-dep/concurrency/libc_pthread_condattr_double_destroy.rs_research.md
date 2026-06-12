# Research: sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_condattr_double_destroy.rs

## Purpose
This file is a fail-dep concurrency regression named `libc_pthread_condattr_double_destroy`. It is intentionally written to trigger a specific Miri diagnostic: //~^ ERROR: /Undefined Behavior: reading memory .*, but memory is uninitialized/

## Important APIs/Data Structures
Important APIs/data structures are platform or libc thread primitive; functions/items include `main`; imports include the Rust prelude and APIs visible in `libc_pthread_condattr_double_destroy`. Compiletest directives: ignore-target: windows # No pthreads on Windows; ignore-target: apple # Our macOS condattr don't have any fields so we do not notice this.; normalize-stderr-test: "(\n)ALLOC \(.*\) \{\n(.*\n)*\}(\n)" -> "${1}ALLOC DUMP${3}"; normalize-stderr-test: "\[0x[0-9a-z]..0x[0-9a-z]\]" -> "[0xX..0xY]"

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
