# Research: sources/rust/src/tools/clippy/tests/ui/nonminimal_bool_methods_unfixable.rs

## Purpose

This is a Clippy UI test for `nonminimal_bool` (boolean expressions that can be simplified without changing semantics). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 2 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `nonminimal_bool`. Functions and methods exercised: `issue_13436`, `main`. Local data types and modules: structs none; enums none; traits none; modules none. Notable method or associated-call surface: `is_some_and`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include only straight-line declarations, and the test relies on compiletest comparing 2 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: `//@no-rustfix`. Crate-level attributes configure `warn(clippy::nonminimal_bool)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `nonminimal_bool` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is `//@no-rustfix`.

## Risks

For `nonminimal_bool`, the fixture intentionally includes cases where automated suggestions should be withheld or marked non-machine-applicable; the fixture exercises machine-applicable rewrites, so span precision and formatting preservation are central; macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 2 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is `//@no-rustfix`. Annotation-like diagnostic comments counted: 2.
