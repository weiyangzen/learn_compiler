# Research: sources/rust/src/tools/miri/tests/pass/stacked_borrows/stack-printing.rs

## Purpose
This test checks Miri extern hooks that expose allocation ids and print borrow-stack state for Stacked Borrows diagnostics.

## Important APIs/data structures
Important APIs are extern `miri_get_alloc_id`, `miri_print_borrow_state`, manual allocation via `std::alloc`, and `ManuallyDrop` to keep allocation lifetime controlled. File-local definitions include `miri_get_alloc_id`, `miri_print_borrow_state`, `get_alloc_id`, `print_borrow_stacks`, `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `miri_get_alloc_id`, `miri_print_borrow_state`, `get_alloc_id`, `print_borrow_stacks`, `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use std::alloc::{self, Layout};`, `use std::mem::ManuallyDrop;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; provenance and borrow-model options are part of the contract, not incidental configuration.

## Test/build signals
Build/test signals are embedded in the test header: `//@compile-flags: -Zmiri-permissive-provenance -Zmiri-provenance-gc=0`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
