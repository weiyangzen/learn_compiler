# Research: sources/rust/src/tools/clippy/tests/ui/non_std_lazy_static/non_std_lazy_static_fixable.rs

## Purpose

This is a Clippy UI test for `non_std_lazy_statics` (lazy static patterns from external crates that can use standard-library lazy primitives). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 7 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `non_std_lazy_statics`. Functions and methods exercised: `main`, `non_static`, `calling_replaceable_fns`. Local data types and modules: structs none; enums none; traits none; modules `once_cell_lazy_with_fns`, `msrv_not_meet`, `external_macros`, `issue14729`. Notable method or associated-call surface: `to_uppercase`, `len`, `is_ascii`, `to_lowercase`, `to_string`. Macros appearing in the fixture include `lazy_static`, `once_cell::external`, `lazy_static::external`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `if`, `else`, and the test relies on compiletest comparing 7 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `use once_cell::sync::Lazy`, `use once_cell::sync::Lazy`, `use lazy_static::lazy_static`, `use once_cell::sync::Lazy`, `use once_cell::sync::Lazy`. Compiletest directives: `//@aux-build:once_cell.rs`, `//@aux-build:lazy_static.rs`. Crate-level attributes configure `warn(clippy::non_std_lazy_statics)`, `allow(static_mut_refs)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `non_std_lazy_statics` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is `//@aux-build:once_cell.rs`, `//@aux-build:lazy_static.rs`; rustfix policy is implicit/default for the test suite.

## Risks

For `non_std_lazy_statics`, the fixture exercises machine-applicable rewrites, so span precision and formatting preservation are central; macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; unsafe or ABI-sensitive snippets make semantic preservation more important than style simplification. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 7 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is `//@aux-build:once_cell.rs`, `//@aux-build:lazy_static.rs`. Annotation-like diagnostic comments counted: 7.
