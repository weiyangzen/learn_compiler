# Research: sources/rust/src/tools/clippy/tests/ui/partial_pub_fields.rs

## Purpose

This is a Clippy UI test for `partial_pub_fields` (public fields on otherwise partially private types). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 4 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `partial_pub_fields`. Functions and methods exercised: `main`. Local data types and modules: structs `FileSet`, `Color`, `Point`, `Visibility`, `Empty1`, `Empty2`, `Empty3`, `Single1`, `Single2`, `Single3`, plus 1 more; enums none; traits none; modules none. Notable method or associated-call surface: no method-heavy API surface.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include only straight-line declarations, and the test relies on compiletest comparing 4 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `use std::collections::HashMap`. Compiletest directives: none. Crate-level attributes configure `allow(unused)`, `warn(clippy::partial_pub_fields)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `partial_pub_fields` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `partial_pub_fields`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 4 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 4.
