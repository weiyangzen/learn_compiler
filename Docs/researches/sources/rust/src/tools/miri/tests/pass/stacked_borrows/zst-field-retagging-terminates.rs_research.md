# Research: sources/rust/src/tools/miri/tests/pass/stacked_borrows/zst-field-retagging-terminates.rs

## Purpose
This tiny regression test ensures retagging zero-sized fields terminates instead of looping during Stacked Borrows instrumentation.

## Important APIs/data structures
Important behavior is construction, field access, and `drop` of copy zero-sized values in `main`. File-local definitions include `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
The file has no notable external imports; it relies primarily on core language constructs and the surrounding test harness.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; provenance and borrow-model options are part of the contract, not incidental configuration.

## Test/build signals
Build/test signals are embedded in the test header: `#![allow(dropping_copy_types)]`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
