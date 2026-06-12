# Research: sources/rust/src/tools/clippy/tests/ui/no_effect_async_fn.rs

## Purpose

This is a Clippy UI test for `no_effect_underscore_binding` (`no_effect_underscore_binding` lint behavior). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 4 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `no_effect_underscore_binding`. Functions and methods exercised: `bar`, `foo`, `num`. Local data types and modules: structs `Bar`; enums none; traits `AsyncTrait`; modules none. Notable method or associated-call surface: no method-heavy API surface.

## Control Flow

the test is organized around `bar`, `foo`, `num`. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `for`, and the test relies on compiletest comparing 4 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: none. Crate-level attributes configure `warn(clippy::no_effect_underscore_binding)`, `no_main`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `no_effect_underscore_binding` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `no_effect_underscore_binding`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; async lowering can obscure the source shape that the lint is trying to report. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 4 `//~` annotations, and unchanged stderr/fixed-output expectations. The file is a library/auxiliary-style fixture; directive coverage is absent. Annotation-like diagnostic comments counted: 4.
