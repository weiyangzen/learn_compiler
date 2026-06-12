# Research: sources/rust/src/tools/miri/tests/pass/unsized.rs

## Purpose
This pass test covers unsized function parameters and unsized field projection, including custom MIR construction.

## Important APIs/data structures
Important APIs are `unsized_fn_params`, `custom_mir`, `std::intrinsics::mir::*`, `S`, and functions `f0` through `f3`. File-local definitions include `unsized_params`, `f0`, `f1`, `f2`, `f3`, `unsized_field_projection`, `S`, `f`, `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `unsized_params`, `f0`, `f1`, `f2`, `f3`, `unsized_field_projection`, `S`, `f`, `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use std::intrinsics::mir::*;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: provenance and borrow-model options are part of the contract, not incidental configuration.

## Test/build signals
Build/test signals are embedded in the test header: `//@revisions: stack tree tree_implicit_writes`, `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`, `//@[tree]compile-flags: -Zmiri-tree-borrows`, `#![feature(unsized_fn_params)]`, `#![feature(custom_mir, core_intrinsics)]`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
