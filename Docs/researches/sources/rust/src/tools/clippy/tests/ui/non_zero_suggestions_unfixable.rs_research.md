# Research: sources/rust/src/tools/clippy/tests/ui/non_zero_suggestions_unfixable.rs

## Purpose

This is a Clippy UI test for `non_zero_suggestions` (integer construction patterns that should prefer `NonZero*` constructors). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 3 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `non_zero_suggestions`. Functions and methods exercised: `main`, `return_non_zero`, `some_fn_that_only_takes_u64`. Local data types and modules: structs none; enums none; traits none; modules none. Notable method or associated-call surface: `unwrap`, `get`, `into`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include only straight-line declarations, and the test relies on compiletest comparing 3 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `use std::num::{NonZeroI8, NonZeroI16, NonZeroU8, NonZeroU16, NonZeroU32, NonZeroU64, NonZeroUsize}`. Compiletest directives: `//@no-rustfix`. Crate-level attributes configure `warn(clippy::non_zero_suggestions)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `non_zero_suggestions` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is `//@no-rustfix`.

## Risks

For `non_zero_suggestions`, the fixture intentionally includes cases where automated suggestions should be withheld or marked non-machine-applicable; the fixture exercises machine-applicable rewrites, so span precision and formatting preservation are central; macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 3 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is `//@no-rustfix`. Annotation-like diagnostic comments counted: 3.
