# Research: sources/rust/src/tools/clippy/tests/ui/non_std_lazy_static/non_std_lazy_static_other_once_cell.rs

## Purpose

This is a Clippy UI test for `non_std_lazy_statics` (lazy static patterns from external crates that can use standard-library lazy primitives). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 0 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `non_std_lazy_statics`. Functions and methods exercised: `use_once_cell_race`. Local data types and modules: structs none; enums none; traits none; modules none. Notable method or associated-call surface: `get`, `to_uppercase`.

## Control Flow

the test is organized around `use_once_cell_race`. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include only straight-line declarations, and the test relies on compiletest comparing 0 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `use once_cell::sync::Lazy`. Compiletest directives: `//@ check-pass`, `//@aux-build:once_cell.rs`. Crate-level attributes configure `warn(clippy::non_std_lazy_statics)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `non_std_lazy_statics` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is `//@aux-build:once_cell.rs`; rustfix policy is implicit/default for the test suite.

## Risks

For `non_std_lazy_statics`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 0 `//~` annotations, and unchanged stderr/fixed-output expectations. The file is a library/auxiliary-style fixture; directive coverage is `//@ check-pass`, `//@aux-build:once_cell.rs`. Annotation-like diagnostic comments counted: 0.
