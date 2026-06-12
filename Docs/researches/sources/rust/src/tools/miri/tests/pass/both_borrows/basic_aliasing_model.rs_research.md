# Research: sources/rust/src/tools/miri/tests/pass/both_borrows/basic_aliasing_model.rs

## Purpose
Large aliasing-model regression suite covering shared/mutable/raw references, partial invalidation, disjoint subborrows, array casts, boxes, cells, ZSTs, and pinned values.

## Important APIs/Data Structures
- Entry points and helpers: `main`, `read_does_not_invalidate1`, `read_does_not_invalidate2`, `mut_raw_then_mut_shr`, `mut_shr_then_mut_raw`, `mut_raw_mut`, `partially_invalidate_mut`, `drop_after_sharing`, `two_raw`, `shr_and_raw`, `disjoint_mutable_subborrows`, `raw_ref_to_part`, `array_casts`, `mut_below_shr`, `wide_raw_ptr_in_tuple`, `not_unpin_not_protected`, `write_does_not_invalidate_all_aliases`, `box_into_raw_allows_interior_mutable_alias`, `cell_inside_struct`, `zst`, `mut_derefer`.
- Local data structures: no substantial custom types; the test primarily uses standard, libc, or crate-provided types.
- Important called APIs: `std/core::alloc::`, `std/core::any::Any`, `std/core::cell::Cell`, `std/core::marker::PhantomPinned`, `std/core::mem`, `std/core::mem::transmute::`, `std/core::ptr`.

## Control Flow
`main` drives the scenario by invoking `read_does_not_invalidate1`, `read_does_not_invalidate2`, `mut_raw_then_mut_shr`, `mut_shr_then_mut_raw`, `mut_raw_mut`, `partially_invalidate_mut`, `drop_after_sharing`, `two_raw`, `shr_and_raw`, `disjoint_mutable_subborrows`, `raw_ref_to_part`, `array_casts`, `mut_below_shr`, `wide_raw_ptr_in_tuple`, `not_unpin_not_protected`, `write_does_not_invalidate_all_aliases`, `box_into_raw_allows_interior_mutable_alias`, `cell_inside_struct`, `zst`, `mut_derefer`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result.

## Dependencies
- Test directives: `//@revisions: stack tree tree_implicit_writes`; `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`; `//@[tree]compile-flags: -Zmiri-tree-borrows`.
- Source dependencies include imports `std::alloc::{Layout, alloc, dealloc}`, `std::cell::Cell`, `std::ptr`.

## Integration Points
- This is a Miri borrow-model pass test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.
- It is also tied to stacked-borrows/tree-borrows revision coverage.

## Risks
- This is one of the highest-risk borrow-model files: small changes in stacked/tree-borrows rules can invalidate many tests or hide real aliasing bugs.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
