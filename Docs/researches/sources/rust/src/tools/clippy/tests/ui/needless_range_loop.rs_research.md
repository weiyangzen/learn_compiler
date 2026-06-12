# Research: sources/rust/src/tools/clippy/tests/ui/needless_range_loop.rs

## Purpose

This is a Clippy UI test for `needless_range_loop` (index-based range loops that can be expressed with iterators or `enumerate`). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 16 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `needless_range_loop`. Functions and methods exercised: `main`, `f`, `g`, `index`, `partition`, `manual_copy_same_destination`, `new_for_index`, `test`, `needless_loop`, `issue_15068`. Local data types and modules: structs `Test`; enums none; traits `Handle`; modules `issue_2496`. Notable method or associated-call surface: `len`, `swap`, `unwrap_or_else`, `split_at`, `index`. Macros appearing in the fixture include `vec`, `println`, `panic`, `unimplemented`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `if`, `else`, `for`, `?`, and the test relies on compiletest comparing 16 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `use std::hint::black_box`. Compiletest directives: `//@no-rustfix`. Crate-level attributes configure `warn(clippy::needless_range_loop)`, `allow( clippy::uninlined_format_args, clippy::unnecessary_literal_unwrap, clippy::useless_vec, clippy::manual_slice_fill`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `needless_range_loop` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is `//@no-rustfix`.

## Risks

For `needless_range_loop`, the fixture intentionally includes cases where automated suggestions should be withheld or marked non-machine-applicable; macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 16 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is `//@no-rustfix`. Annotation-like diagnostic comments counted: 16.
