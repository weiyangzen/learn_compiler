# Research: sources/rust/src/tools/clippy/tests/ui/needless_pass_by_ref_mut2.rs

## Purpose

This is a Clippy UI test for `needless_pass_by_ref_mut` (parameters accepted as `&mut` even though the body only needs shared access). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 3 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `needless_pass_by_ref_mut`. Functions and methods exercised: `inner_async3`, `inner_async4`, `main`, `issue16267`. Local data types and modules: structs none; enums none; traits none; modules none. Notable method or associated-call surface: no method-heavy API surface. Macros appearing in the fixture include `println`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `for`, and the test relies on compiletest comparing 3 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: none. Crate-level attributes configure `allow(clippy::redundant_closure_call)`, `warn(clippy::needless_pass_by_ref_mut)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `needless_pass_by_ref_mut` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `needless_pass_by_ref_mut`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; async lowering can obscure the source shape that the lint is trying to report. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 3 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 3.
