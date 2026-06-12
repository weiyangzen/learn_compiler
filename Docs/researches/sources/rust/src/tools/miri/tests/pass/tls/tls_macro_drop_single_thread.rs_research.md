# Research: sources/rust/src/tools/miri/tests/pass/tls/tls_macro_drop_single_thread.rs

## Purpose
This single-thread TLS test isolates destructor behavior for nested `thread_local!` values without cross-thread scheduling.

## Important APIs/data structures
Important structures are `Foo`, `Bar`, their `Drop` implementations, and main-thread TLS access order. File-local definitions include `Bar`, `drop`, `Foo`, `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `Bar`, `drop`, `Foo`, `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
The file has no notable external imports; it relies primarily on core language constructs and the surrounding test harness.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively.

## Test/build signals
Build signal is the Miri pass-test harness: the program should compile and execute to completion with assertions intact.
