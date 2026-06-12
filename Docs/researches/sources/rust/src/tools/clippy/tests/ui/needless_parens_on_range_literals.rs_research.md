# Research: sources/rust/src/tools/clippy/tests/ui/needless_parens_on_range_literals.rs

## Purpose

This is a Clippy UI test for `needless_parens_on_range_literals` (parentheses around range endpoint literals that do not change parsing). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 6 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `needless_parens_on_range_literals`. Functions and methods exercised: `main`. Local data types and modules: structs none; enums none; traits none; modules none. Notable method or associated-call surface: no method-heavy API surface.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include only straight-line declarations, and the test relies on compiletest comparing 6 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: `//@edition:2018`. Crate-level attributes configure `warn(clippy::needless_parens_on_range_literals)`, `allow(clippy::almost_complete_range)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `needless_parens_on_range_literals` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `needless_parens_on_range_literals`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 6 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is `//@edition:2018`. Annotation-like diagnostic comments counted: 6.
