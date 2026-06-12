# Research: sources/rust/src/tools/clippy/tests/ui/option_as_ref_cloned.rs

## Purpose

This is a Clippy UI test for `option_as_ref_cloned` (`Option::as_ref().cloned()` patterns better expressed with `cloned` or `clone` directly). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 3 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `option_as_ref_cloned`. Functions and methods exercised: `main`. Local data types and modules: structs none; enums none; traits none; modules none. Notable method or associated-call surface: `as_ref`, `cloned`, `as_mut`. Macros appearing in the fixture include `cloned_recv`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include only straight-line declarations, and the test relies on compiletest comparing 3 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: none. Crate-level attributes configure `warn(clippy::option_as_ref_cloned)`, `allow(clippy::clone_on_copy)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `option_as_ref_cloned` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `option_as_ref_cloned`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 3 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 3.
