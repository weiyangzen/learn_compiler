# Research: sources/rust/src/tools/miri/tests/pass/slices.rs

## Purpose
This pass test stresses slice creation, projection, iteration, invalidation, unsized metadata, and raw-slice behavior under strict provenance and borrow-model revisions.

## Important APIs/data structures
Important APIs include `std::slice`, raw pointer slice constructors, ZST slices, mutable/immutable slice iteration, `layout_for_ptr`, and helper functions `foo`, `foo_mut`, `uninit_slice`, and `large_raw_slice`. File-local definitions include `slice_of_zst`, `foo`, `foo_mut`, `test_iter_ref_consistency`, `test`, `test_mut`, `uninit_slice`, `test_for_invalidated_pointers`, `large_raw_slice`, `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `slice_of_zst`, `foo`, `foo_mut`, `test_iter_ref_consistency`, `test`, `test_mut`, `uninit_slice`, `test_for_invalidated_pointers`, `large_raw_slice`, `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use std::{ptr, slice};`, `use std::fmt::Debug;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; provenance and borrow-model options are part of the contract, not incidental configuration.

## Test/build signals
Build/test signals are embedded in the test header: `//@revisions: stack tree tree_implicit_writes`, `//@[tree]compile-flags: -Zmiri-tree-borrows`, `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`, `//@compile-flags: -Zmiri-strict-provenance`, `#![feature(slice_partition_dedup)]`, `#![feature(layout_for_ptr)]`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
