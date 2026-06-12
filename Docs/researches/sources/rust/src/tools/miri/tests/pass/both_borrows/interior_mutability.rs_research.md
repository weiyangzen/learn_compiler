# Research: sources/rust/src/tools/miri/tests/pass/both_borrows/interior_mutability.rs

## Purpose
This file is a self-contained Miri pass test focused on interior mutability interactions with alias tracking. Within the listed subset it contributes coverage for borrow-model behavior under both Stacked Borrows and Tree Borrows revisions, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: also turning this into a frozen ref now must work Getting a pointer into a union with interior mutability used to be tricky business (https://github.com/rust-lang/miri/issues/615), but it should work

## Important APIs/Data Structures
- Public or local functions exercised: `aliasing_mut_and_shr`, `inner`, `aliasing_frz_and_shr`, `inner`, `into_interior_mutability`, `unsafe_cell_2phase`, `unsafe_cell_deallocate`, `f`, `unsafe_cell_invalidate`, `f`, plus 9 more.
- Local data structures: structs none; enums none; traits `Thing`.
- Imported APIs: `use std::cell::{Cell, Ref, RefCell, RefMut, UnsafeCell}`, `use std::mem::{self, MaybeUninit}`, `use std::cell::Cell`.
- Semantics touched by the code include `unsafe`, `assert`, `assert_eq!`, `Box`, `Cell`, `RefCell`, `UnsafeCell`, `transmute`, `MaybeUninit`, `alloc`, `dealloc`.

## Control Flow
`main` drives the test by invoking or constructing `aliasing_mut_and_shr`, `aliasing_frz_and_shr`, `into_interior_mutability`, `unsafe_cell_2phase`, `unsafe_cell_deallocate`, `unsafe_cell_invalidate`, `refcell_basic`, `ref_protector`, `ref_mut_protector`, `rust_issue_68303`, plus 6 more. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions split the scenario into 19 focused checks, keeping each assertion close to the language feature or library API being interpreted.

## Dependencies
The source declares revisions `//@revisions: stack tree tree_implicit_writes`; compile flags `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`; `//@[tree]compile-flags: -Zmiri-tree-borrows`; other directives `#![allow(dangerous_implicit_autorefs)]`.
Runtime dependencies are standard allocation, collection, or allocator interfaces; Rust ABI lowering and C ABI call handling; raw pointer, metadata, and provenance operations; interior mutability primitives. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.
Because it lives under `both_borrows`, the same scenario is intended to exercise multiple borrow-tracking implementations and catch differences between Stacked Borrows and Tree Borrows.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.
- compile flags are part of the contract; removing them can make the test cover a different semantics.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
