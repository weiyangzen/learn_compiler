# Research: sources/rust/src/tools/clippy/tests/ui/non_expressive_names.rs

## Purpose

This is a Clippy UI test for `println_empty_string` (`println_empty_string` lint behavior); `let_unit_value` (`let_unit_value` lint behavior); `single_match` (`single_match` lint behavior). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 6 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `println_empty_string`, `let_unit_value`, `single_match`. Functions and methods exercised: `fill`, `underscores_and_numbers`, `issue2927`, `issue3078`, `bar`, `main`. Local data types and modules: structs `InstSplit`, `Bar`; enums `MaybeInst`; traits none; modules none. Notable method or associated-call surface: no method-heavy API surface. Macros appearing in the fixture include `panic`, `unimplemented`, `format`, `stringify`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `match`, `?`, and the test relies on compiletest comparing 6 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: none. Crate-level attributes configure `allow(clippy::println_empty_string, non_snake_case, clippy::let_unit_value)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `println_empty_string`, `let_unit_value`, `single_match` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `println_empty_string`, `let_unit_value`, `single_match`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 6 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 6.
