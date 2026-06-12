# Research: sources/rust/src/tools/miri/tests/pass/tree_borrows/copy-nonoverlapping.rs

## Purpose
This Tree Borrows pass test validates the borrow-state scenario named `copy-nonoverlapping.rs`.

## Important APIs/data structures
Important APIs are raw and reference access patterns, `UnsafeCell`/`Cell` where present, local `utils` diagnostics where imported, and the file-specific helper functions. File-local definitions include `main`, `test_to_from`, `test_from_to`.

## Control flow
Control flow starts at `main`, then calls or exercises `main`, `test_to_from`, `test_from_to`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
The file has no notable external imports; it relies primarily on core language constructs and the surrounding test harness.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; provenance and borrow-model options are part of the contract, not incidental configuration.

## Test/build signals
Build/test signals are embedded in the test header: `//@revisions: tree tree_implicit_writes`, `//@[tree]compile-flags: -Zmiri-tree-borrows`, `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
