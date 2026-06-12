# Research: sources/rust/src/tools/miri/tests/pass/vec.rs

## Purpose
This broad pass test validates `Vec` allocation, iteration, pointer stability expectations, reallocation, sorting, swapping, extraction, and panic cleanup.

## Important APIs/data structures
Important APIs include `Vec`, `vec!`, into-iter variants, iterator chunk/advance features, pointer-stability helpers, `Foo` drop behavior, `extract_if`, and macro cleanup paths. File-local definitions include `test_all_refs`, `make_vec`, `make_vec_macro`, `make_vec_macro_repeat`, `make_vec_macro_repeat_zeroed`, `vec_into_iter`, `vec_into_iter_rev`, `vec_into_iter_zst`, `vec_into_iter_rev_zst`, `vec_iter_and_mut`, `vec_iter_and_mut_rev`, `vec_reallocate`, `vec_push_ptr_stable`, `vec_extend_ptr_stable`, `vec_truncate_ptr_stable`, `push_str_ptr_stable`, `sort`, `swap`, and others.

## Control flow
Control flow starts at `main`, then calls or exercises `test_all_refs`, `make_vec`, `make_vec_macro`, `make_vec_macro_repeat`, `make_vec_macro_repeat_zeroed`, `vec_into_iter`, `vec_into_iter_rev`, `vec_into_iter_zst`, `vec_into_iter_rev_zst`, `vec_iter_and_mut`, `vec_iter_and_mut_rev`, `vec_reallocate`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
The file has no notable external imports; it relies primarily on core language constructs and the surrounding test harness.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; provenance and borrow-model options are part of the contract, not incidental configuration.

## Test/build signals
Build/test signals are embedded in the test header: `//@revisions: stack tree tree_implicit_writes`, `//@compile-flags: -Zmiri-strict-provenance`, `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`, `//@[tree]compile-flags: -Zmiri-tree-borrows`, `#![feature(iter_advance_by, iter_next_chunk)]`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
