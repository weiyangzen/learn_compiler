# Research: sources/rust/src/tools/clippy/tests/ui/needless_return_with_question_mark.rs

## Purpose

This is a Clippy UI test for `needless_return` (explicit `return` expressions where tail expressions are sufficient); `no_effect` (expressions or statements that compute a value and discard it without side effects); `unit_arg` (`unit_arg` lint behavior); `useless_conversion` (`useless_conversion` lint behavior). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 4 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `needless_return`, `no_effect`, `unit_arg`, `useless_conversion`. Functions and methods exercised: `a`, `b`, `c`, `main`, `issue11616`, `issue11982`, `foo`, `from`, `issue11982_no_conversion`, `general_return`, `async_fn`, `async_block`, `async_block_final_stmt`. Local data types and modules: structs `Error`; enums none; traits none; modules `bar`. Notable method or associated-call surface: `map`, `into`. Macros appearing in the fixture include `external`, `with_span`, `panic`, `vec`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `if`, `else`, `match`, `for`, `return`, `?`, and the test relies on compiletest comparing 4 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `extern crate proc_macros`. Compiletest directives: `//@aux-build:proc_macros.rs`. Crate-level attributes configure `allow( clippy::needless_return, clippy::no_effect, clippy::unit_arg, clippy::useless_conversion, clippy::diverging_sub_e`. The fixture also touches proc-macro crate behavior through `proc_macro` APIs or crate-type directives.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `needless_return`, `no_effect`, `unit_arg`, `useless_conversion` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is `//@aux-build:proc_macros.rs`; rustfix policy is implicit/default for the test suite.

## Risks

For `needless_return`, `no_effect`, `unit_arg`, `useless_conversion`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; unsafe or ABI-sensitive snippets make semantic preservation more important than style simplification; async lowering can obscure the source shape that the lint is trying to report. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 4 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is `//@aux-build:proc_macros.rs`. Annotation-like diagnostic comments counted: 4.
