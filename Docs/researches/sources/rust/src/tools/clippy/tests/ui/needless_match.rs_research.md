# Research: sources/rust/src/tools/clippy/tests/ui/needless_match.rs

## Purpose

This is a Clippy UI test for `needless_match` (matches that only reproduce `Option`, `Result`, or identity-like values). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 15 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `needless_match`. Functions and methods exercised: `useless_match`, `custom_type_match`, `option_match`, `func_ret_err`, `result_match`, `if_let_option`, `do_something`, `if_let_option_result`, `f`, `if_let_result`, `if_let_custom_enum`, `match_test`, `optmap`, `lint_tests`, `as_mut`, `wildcard_if`, plus 6 more. Local data types and modules: structs `Struct`; enums `Simple`, `E`, `Complex`; traits `Trait`, `Tr`; modules `issue8542`, `issue8551`, `issue9084`. Notable method or associated-call surface: no method-heavy API surface. Macros appearing in the fixture include `println`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `if`, `else`, `match`, `for`, `return`, `?`, and the test relies on compiletest comparing 15 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: none. Crate-level attributes configure `warn(clippy::needless_match)`, `allow(clippy::manual_map, clippy::question_mark)`, `allow(dead_code)`, `allow(unused)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `needless_match` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `needless_match`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 15 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 15.
