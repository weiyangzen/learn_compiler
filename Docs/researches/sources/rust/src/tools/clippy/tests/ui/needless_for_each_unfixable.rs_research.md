# Research: sources/rust/src/tools/clippy/tests/ui/needless_for_each_unfixable.rs

## Purpose

This is a Clippy UI test for `needless_for_each` (`Iterator::for_each` calls whose closures are clearer as `for` loops). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 3 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `needless_for_each`. Functions and methods exercised: `main`, `issue9912`. Local data types and modules: structs none; enums none; traits none; modules none. Notable method or associated-call surface: `iter`, `for_each`. Macros appearing in the fixture include `println`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `if`, `else`, `loop`, `break`, and the test relies on compiletest comparing 3 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: `//@no-rustfix: overlapping suggestions`. Crate-level attributes configure `warn(clippy::needless_for_each)`, `allow(clippy::needless_return)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `needless_for_each` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is `//@no-rustfix: overlapping suggestions`.

## Risks

For `needless_for_each`, the fixture intentionally includes cases where automated suggestions should be withheld or marked non-machine-applicable; the fixture exercises machine-applicable rewrites, so span precision and formatting preservation are central; macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 3 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is `//@no-rustfix: overlapping suggestions`. Annotation-like diagnostic comments counted: 3.
