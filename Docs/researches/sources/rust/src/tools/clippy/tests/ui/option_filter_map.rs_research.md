# Research: sources/rust/src/tools/clippy/tests/ui/option_filter_map.rs

## Purpose

This is a Clippy UI test for `option_filter_map` (`Option::map(...).flatten()` or filter-like patterns with a clearer combinator). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 8 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `option_filter_map`. Functions and methods exercised: `main`, `odds_out`. Local data types and modules: structs none; enums none; traits none; modules none. Notable method or associated-call surface: `map`, `filter`, `is_some`, `unwrap`, `into_iter`. Macros appearing in the fixture include `vec`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `if`, `else`, and the test relies on compiletest comparing 8 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: none. Crate-level attributes configure `warn(clippy::option_filter_map)`, `allow(clippy::map_flatten, clippy::some_filter, clippy::unnecessary_map_on_constructor)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `option_filter_map` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `option_filter_map`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 8 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 8.
