# Research: sources/rust/src/tools/clippy/tests/ui/non_minimal_cfg.rs

## Purpose

This is a Clippy UI test for `non_minimal_cfg` (cfg predicates with redundant `all` or `any` structure). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 4 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `non_minimal_cfg`. Functions and methods exercised: `hermit`, `wasi`, `the_end`, `any`, `main`. Local data types and modules: structs none; enums none; traits none; modules none. Notable method or associated-call surface: no method-heavy API surface.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include only straight-line declarations, and the test relies on compiletest comparing 4 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: none. Crate-level attributes configure `allow(unused)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `non_minimal_cfg` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `non_minimal_cfg`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; configuration attributes can create edition- or target-dependent source shapes. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 4 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 4.
