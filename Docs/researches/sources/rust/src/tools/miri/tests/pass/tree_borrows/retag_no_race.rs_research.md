# Research: sources/rust/src/tools/miri/tests/pass/tree_borrows/retag_no_race.rs

## Purpose
This Tree Borrows pass test validates the borrow-state scenario named `retag_no_race.rs`.

## Important APIs/data structures
Important APIs are raw and reference access patterns, `UnsafeCell`/`Cell` where present, local `utils` diagnostics where imported, and the file-specific helper functions. File-local definitions include `SendPtr`, `synchronized`, `thread_1`, `thread_2`, `write`, `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `SendPtr`, `synchronized`, `thread_1`, `thread_2`, `write`, `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use std::ptr::addr_of_mut;`, `use std::sync::{Arc, Barrier};`, `use std::thread;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; provenance and borrow-model options are part of the contract, not incidental configuration.

## Test/build signals
Build/test signals are embedded in the test header: `//@compile-flags: -Zmiri-tree-borrows`, `//@compile-flags: -Zmiri-deterministic-concurrency`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
