# Research: sources/rust/src/tools/clippy/tests/ui/non_canonical_partial_ord_impl.rs

## Purpose

This is a Clippy UI test for `needless_return` (explicit `return` expressions where tail expressions are sufficient). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 5 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `needless_return`. Functions and methods exercised: `cmp`, `partial_cmp`, `eq`. Local data types and modules: structs `A`, `B`, `C`, `D`, `E`, `Uwu`, `F`, `G`, `H`, `I`, plus 3 more; enums none; traits none; modules `issue12788`. Notable method or associated-call surface: `cmp`, `into`. Macros appearing in the fixture include `todo`, `inline`, `external`, `with_span`.

## Control Flow

the test is organized around `cmp`, `partial_cmp`, `eq`. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `if`, `for`, `return`, and the test relies on compiletest comparing 5 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `extern crate proc_macros`, `use proc_macros::inline_macros`, `use std::cmp::Ordering`, `use std::cmp::Ordering`, `use proc_macros::{external, with_span}`. Compiletest directives: `//@aux-build:proc_macro_derive.rs`. Crate-level attributes configure `no_main`. The fixture also touches proc-macro crate behavior through `proc_macro` APIs or crate-type directives.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `needless_return` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is `//@aux-build:proc_macro_derive.rs`; rustfix policy is implicit/default for the test suite.

## Risks

For `needless_return`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; unsafe or ABI-sensitive snippets make semantic preservation more important than style simplification. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 5 `//~` annotations, and unchanged stderr/fixed-output expectations. The file is a library/auxiliary-style fixture; directive coverage is `//@aux-build:proc_macro_derive.rs`. Annotation-like diagnostic comments counted: 5.
