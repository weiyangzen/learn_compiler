# Research: sources/rust/src/tools/miri/tests/pass/vecdeque.rs

## Purpose
This pass test validates `VecDeque` reference and iteration behavior under strict provenance and borrow-model revisions.

## Important APIs/data structures
Important API surface is `std::collections::VecDeque`, `test_all_refs`, and `main` scenarios that cover front/back storage behavior. File-local definitions include `test_all_refs`, `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `test_all_refs`, `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use std::collections::VecDeque;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: provenance and borrow-model options are part of the contract, not incidental configuration.

## Test/build signals
Build/test signals are embedded in the test header: `//@revisions: stack tree tree_implicit_writes`, `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`, `//@compile-flags: -Zmiri-strict-provenance`, `//@[tree]compile-flags: -Zmiri-tree-borrows`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
