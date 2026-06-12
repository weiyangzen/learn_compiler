# Research: sources/rust/src/tools/clippy/tests/ui/partialeq_ne_impl.rs

## Purpose

This is a Clippy UI test for `partialeq_ne_impl` (manual `PartialEq::ne` implementations that should normally rely on the default). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 1 expected diagnostic annotation marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `partialeq_ne_impl`. Functions and methods exercised: `eq`, `ne`, `main`. Local data types and modules: structs `Foo`, `Bar`; enums none; traits none; modules none. Notable method or associated-call surface: no method-heavy API surface.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `for`, and the test relies on compiletest comparing 1 annotated diagnostic site with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: none. Crate-level attributes configure `allow(dead_code)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `partialeq_ne_impl` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `partialeq_ne_impl`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 1 `//~` annotation, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 1.
