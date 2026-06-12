# Research: sources/rust/src/tools/miri/tests/pass/tree_borrows/wildcard/formatting.rs

## Purpose
This Tree Borrows wildcard-provenance pass test validates the scenario named `formatting.rs` under permissive provenance.

## Important APIs/data structures
Important APIs are raw pointer exposure/reborrow operations, wildcard provenance behavior, and helper functions listed in the file. File-local definitions include `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `mod utils;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; provenance and borrow-model options are part of the contract, not incidental configuration.

## Test/build signals
Build/test signals are embedded in the test header: `//@compile-flags: -Zmiri-tree-borrows -Zmiri-permissive-provenance -Zmiri-provenance-gc=0`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
