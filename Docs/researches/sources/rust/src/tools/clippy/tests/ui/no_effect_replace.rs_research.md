# Research: sources/rust/src/tools/clippy/tests/ui/no_effect_replace.rs

## Purpose

This is a Clippy UI test for `no_effect_replace` (string replacement calls whose return values are ignored). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 8 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `no_effect_replace`. Functions and methods exercised: `main`, `f`, `ff`, `y`, `z`, `replace`. Local data types and modules: structs `X`, `Replaceme`; enums none; traits none; modules none. Notable method or associated-call surface: `replace`, `replacen`, `to_string`, `f`, `ff`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include only straight-line declarations, and the test relies on compiletest comparing 8 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: none. Crate-level attributes configure `warn(clippy::no_effect_replace)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `no_effect_replace` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `no_effect_replace`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 8 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 8.
