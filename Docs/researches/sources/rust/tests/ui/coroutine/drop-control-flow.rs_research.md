# Research: sources/rust/tests/ui/coroutine/drop-control-flow.rs

## Purpose
This UI test provides coroutine/generator UI coverage for drop control flow. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn drop`, `fn assert_send`, `fn one_armed_if`, `fn two_armed_if`, `fn if_let`, `fn init_in_if`, `fn init_in_match_arm`, `fn reinit`, `fn loop_uninit`, `fn nested_loop`, `fn loop_continue`, `fn main`, `struct Ptr`, `struct NonSend`, `impl Drop for Ptr`, `impl !Send for NonSend`.
- Notable attributes/features: `coroutine`.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, coroutine closure or block, async/await path, match/branching behavior, trait resolution path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `#![feature(coroutines, negative_impls, stmt_expr_attributes)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- Coroutine lowering is sensitive to generator witness layout, drop tracking, resume types, and feature-gate changes.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
