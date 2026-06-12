# Research: sources/rust/src/tools/clippy/tests/ui/needless_pass_by_ref_mut_2021.rs

## Purpose

This is a Clippy UI test for `needless_pass_by_ref_mut` (parameters accepted as `&mut` even though the body only needs shared access). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 0 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `needless_pass_by_ref_mut`. Functions and methods exercised: `get_mut_unchecked`. Local data types and modules: structs `Data`; enums none; traits none; modules none. Notable method or associated-call surface: `as_ptr`.

## Control Flow

the test is organized around `get_mut_unchecked`. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `?`, and the test relies on compiletest comparing 0 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: `//@edition: 2021`, `//@check-pass`. Crate-level attributes configure `warn(clippy::needless_pass_by_ref_mut)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `needless_pass_by_ref_mut` are validated against generated stderr and, where applicable, rustfix output. It uses 2021 edition-specific expectations. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `needless_pass_by_ref_mut`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; unsafe or ABI-sensitive snippets make semantic preservation more important than style simplification. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 0 `//~` annotations, and unchanged stderr/fixed-output expectations. The file is a library/auxiliary-style fixture; directive coverage is `//@edition: 2021`, `//@check-pass`. Annotation-like diagnostic comments counted: 0.
