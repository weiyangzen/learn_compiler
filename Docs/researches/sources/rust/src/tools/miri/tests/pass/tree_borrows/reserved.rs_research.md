# Research: sources/rust/src/tools/miri/tests/pass/tree_borrows/reserved.rs

## Purpose
This Tree Borrows pass test validates the borrow-state scenario named `reserved.rs`.

## Important APIs/data structures
Important APIs are raw and reference access patterns, `UnsafeCell`/`Cell` where present, local `utils` diagnostics where imported, and the file-specific helper functions. File-local definitions include `main`, `print`, `read_second`, `cell_protected_read`, `cell_unprotected_read`, `cell_unprotected_write`, `int_protected_read`, `int_unprotected_read`, `int_unprotected_write`.

## Control flow
Control flow starts at `main`, then calls or exercises `main`, `print`, `read_second`, `cell_protected_read`, `cell_unprotected_read`, `cell_unprotected_write`, `int_protected_read`, `int_unprotected_read`, `int_unprotected_write`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `mod utils;`, `use std::cell::UnsafeCell;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; provenance and borrow-model options are part of the contract, not incidental configuration.

## Test/build signals
Build/test signals are embedded in the test header: `//@compile-flags: -Zmiri-tree-borrows -Zmiri-provenance-gc=0`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
