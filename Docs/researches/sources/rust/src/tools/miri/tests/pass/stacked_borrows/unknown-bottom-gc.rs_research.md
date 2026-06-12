# Research: sources/rust/src/tools/miri/tests/pass/stacked_borrows/unknown-bottom-gc.rs

## Purpose
This regression test combines permissive provenance with provenance GC to ensure unknown-bottom borrow-stack state remains usable.

## Important APIs/data structures
Important APIs include `std::ptr`, exposed-address style pointer creation, and `main` operations that trigger GC-sensitive pointer handling. File-local definitions include `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use std::ptr;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; provenance and borrow-model options are part of the contract, not incidental configuration.

## Test/build signals
Build/test signals are embedded in the test header: `//@compile-flags: -Zmiri-permissive-provenance`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
