# Research: sources/rust/src/tools/clippy/tests/ui/needless_range_loop2.rs

## Purpose

This is a Clippy UI test for `needless_range_loop` (index-based range loops that can be expressed with iterators or `enumerate`). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 8 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `needless_range_loop`. Functions and methods exercised: `calc_idx`, `main`, `example`. Local data types and modules: structs none; enums none; traits none; modules `issue2277`. Notable method or associated-call surface: `len`, `iter`, `sum`, `map`. Macros appearing in the fixture include `vec`, `println`, `assert_eq`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `for`, and the test relies on compiletest comparing 8 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: `//@no-rustfix`. Crate-level attributes configure `warn(clippy::needless_range_loop)`, `allow(clippy::useless_vec)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `needless_range_loop` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is `//@no-rustfix`.

## Risks

For `needless_range_loop`, the fixture intentionally includes cases where automated suggestions should be withheld or marked non-machine-applicable; macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 8 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is `//@no-rustfix`. Annotation-like diagnostic comments counted: 8.
