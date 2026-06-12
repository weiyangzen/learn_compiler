# Research: sources/rust/src/tools/miri/tests/pass/tree_borrows/tree-borrows.rs

## Purpose
This Tree Borrows pass test validates the borrow-state scenario named `tree-borrows.rs`.

## Important APIs/data structures
Important APIs are raw and reference access patterns, `UnsafeCell`/`Cell` where present, local `utils` diagnostics where imported, and the file-specific helper functions. File-local definitions include `main`, `local_addr_of_mut`, `aliasing_read_only_mutable_refs`, `string_as_mut_ptr`, `two_mut_protected_same_alloc`, `write_second`, `returned_mut_is_usable`, `reborrow`, `direct_mut_to_const_raw`, `array_pointer_access`, `foo`, `access_nexts`.

## Control flow
Control flow starts at `main`, then calls or exercises `main`, `local_addr_of_mut`, `aliasing_read_only_mutable_refs`, `string_as_mut_ptr`, `two_mut_protected_same_alloc`, `write_second`, `returned_mut_is_usable`, `reborrow`, `direct_mut_to_const_raw`, `array_pointer_access`, `foo`, `access_nexts`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use std::{mem, ptr};`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; provenance and borrow-model options are part of the contract, not incidental configuration.

## Test/build signals
Build/test signals are embedded in the test header: `//@revisions: tree tree_implicit_writes`, `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows-implicit-writes`, `//@compile-flags: -Zmiri-tree-borrows`, `#![feature(allocator_api)]`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
