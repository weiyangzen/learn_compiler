# Research: sources/rust/src/tools/clippy/tests/ui/non_expressive_names_error_recovery.rs

## Purpose

This is a Clippy UI test for `non_expressive_names_error_recovery` (`non_expressive_names_error_recovery` lint behavior). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 1 expected diagnostic annotation marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `non_expressive_names_error_recovery`. Functions and methods exercised: `aa`. Local data types and modules: structs `Aa`; enums none; traits none; modules none. Notable method or associated-call surface: no method-heavy API surface.

## Control Flow

the test is organized around `aa`. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include only straight-line declarations, and the test relies on compiletest comparing 1 annotated diagnostic site with Clippy output.

## Dependencies

Imports and extern crates: `use std::marker::PhantomData`. Compiletest directives: none.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `non_expressive_names_error_recovery` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `non_expressive_names_error_recovery`, the main risk is overgeneralizing from the concise examples and causing false positives in nearby valid Rust patterns. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 1 `//~` annotation, and unchanged stderr/fixed-output expectations. The file is a library/auxiliary-style fixture; directive coverage is absent. Annotation-like diagnostic comments counted: 1.
