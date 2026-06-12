# Research: sources/rust/compiler/rustc_thread_pool/src/compile_fail/mod.rs

## Purpose
Collects compile-fail doctest modules that verify the thread-pool APIs reject unsound borrowing and non-`Send` usage at compile time.

## Important APIs/Data Structures
The module declares `quicksort_race1`, `quicksort_race2`, `quicksort_race3`, `rc_return`, `rc_upvar`, and `scope_join_bad`. Each child module contains doctest code annotated with `compile_fail` and expected error codes.

## Control Flow
There is no runtime control flow. Rustdoc discovers the child modules and compiles the doctest snippets, expecting compilation failure.

## Dependencies
Depends on rustdoc compile-fail execution and the crate APIs used by the snippets, mainly `join` and `scope`.

## Integration Points
Included from `lib.rs` as `mod compile_fail;`, making the compile-fail docs part of the crate test surface.

## Risks
Error codes can change across compiler versions, causing brittle doctests even if soundness remains intact. Removing a module would reduce coverage for a specific API type-system guarantee.

## Test/Build Signals
`cargo test` with doctests enabled should compile these snippets and verify the expected failures. Passing compile-fail tests are a signal that `Send`, borrow, and scope lifetime constraints remain enforced.
