# Research: sources/rust/src/tools/clippy/tests/ui/neg_multiply.rs

## Purpose

This is a Clippy UI test for `neg_multiply` (multiplication by a negative literal that can be written as unary negation). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 17 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `neg_multiply`. Functions and methods exercised: `mul`, `main`, `float`, `nested`. Local data types and modules: structs `X`, `Y`; enums none; traits none; modules none. Notable method or associated-call surface: `abs`, `total_cmp`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `for`, and the test relies on compiletest comparing 17 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `use std::ops::Mul`. Compiletest directives: none. Crate-level attributes configure `warn(clippy::neg_multiply)`, `allow(clippy::no_effect, clippy::unnecessary_operation, clippy::precedence)`, `allow(unused)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `neg_multiply` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `neg_multiply`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 17 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 17.
