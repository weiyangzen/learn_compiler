# Research: sources/rust/src/tools/clippy/tests/ui/non_minimal_cfg2.rs

## Purpose

This is a Clippy UI test for `non` (`non` lint behavior). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 2 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `non`. Functions and methods exercised: `all`, `main`. Local data types and modules: structs none; enums none; traits none; modules none. Notable method or associated-call surface: no method-heavy API surface.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include only straight-line declarations, and the test relies on compiletest comparing 2 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: `//@require-annotations-for-level: WARN`. Crate-level attributes configure `allow(unused)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `non` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `non`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; configuration attributes can create edition- or target-dependent source shapes. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 2 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is `//@require-annotations-for-level: WARN`. Annotation-like diagnostic comments counted: 2.
