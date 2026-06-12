# Research: sources/rust/src/tools/miri/tests/pass/zst_variant_drop.rs

## Purpose
This test validates drop behavior for enum variants or statics involving zero-sized values.

## Important APIs/data structures
Important data structures are `Foo`, static `FOO`, `Bar`, and `Drop` implementation side effects. File-local definitions include `Foo`, `drop`, `FOO`, `Bar`, `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `Foo`, `drop`, `FOO`, `Bar`, `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
The file has no notable external imports; it relies primarily on core language constructs and the surrounding test harness.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively.

## Test/build signals
Build signal is the Miri pass-test harness: the program should compile and execute to completion with assertions intact.
