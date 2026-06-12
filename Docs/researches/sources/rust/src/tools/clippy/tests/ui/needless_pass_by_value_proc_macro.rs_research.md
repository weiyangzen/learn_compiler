# Research: sources/rust/src/tools/clippy/tests/ui/needless_pass_by_value_proc_macro.rs

## Purpose

This is a Clippy UI test for `needless_pass_by_value` (owned parameters that are only borrowed and should usually be accepted by reference). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 0 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `needless_pass_by_value`. Functions and methods exercised: `foo`, `bar`, `baz`. Local data types and modules: structs none; enums none; traits none; modules none. Notable method or associated-call surface: no method-heavy API surface. Macros appearing in the fixture include `unimplemented`.

## Control Flow

the test is organized around `foo`, `bar`, `baz`. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include only straight-line declarations, and the test relies on compiletest comparing 0 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `extern crate proc_macro`, `use proc_macro::TokenStream`. Compiletest directives: `//@ check-pass`. Crate-level attributes configure `warn(clippy::needless_pass_by_value)`. The fixture also touches proc-macro crate behavior through `proc_macro` APIs or crate-type directives.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `needless_pass_by_value` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `needless_pass_by_value`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; unsafe or ABI-sensitive snippets make semantic preservation more important than style simplification. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 0 `//~` annotations, and unchanged stderr/fixed-output expectations. The file is a library/auxiliary-style fixture; directive coverage is `//@ check-pass`. Annotation-like diagnostic comments counted: 0.
