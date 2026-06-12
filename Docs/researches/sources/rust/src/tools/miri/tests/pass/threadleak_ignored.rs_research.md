# Research: sources/rust/src/tools/miri/tests/pass/threadleak_ignored.rs

## Purpose
This test verifies `-Zmiri-ignore-leaks` suppresses leak failures for thread-local or thread-owned values with destructors.

## Important APIs/data structures
Important structures are `LoudDrop`, thread-local `X`, `RefCell`, and spawned thread lifetime behavior. File-local definitions include `LoudDrop`, `drop`, `X`, `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `LoudDrop`, `drop`, `X`, `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use std::cell::RefCell;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: provenance and borrow-model options are part of the contract, not incidental configuration.

## Test/build signals
Build/test signals are embedded in the test header: `//@revisions: stack tree tree_implicit_writes`, `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`, `//@[tree]compile-flags: -Zmiri-tree-borrows`, `//@compile-flags: -Zmiri-ignore-leaks`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
