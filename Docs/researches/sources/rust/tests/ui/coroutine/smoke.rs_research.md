# Research: sources/rust/tests/ui/coroutine/smoke.rs

## Purpose
This UI test provides coroutine/generator UI coverage for smoke. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn simple`, `fn return_capture`, `fn simple_yield`, `fn yield_capture`, `fn simple_yield_value`, `fn return_after_yield`, `fn send_and_sync`, `fn assert_send_sync`, `fn send_over_threads`.
- Notable attributes/features: `test`, `coroutine`.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: coroutine closure or block, match/branching behavior, panic/unwind path.
- Top-level items and attributes drive the test; diagnostics can be emitted before runtime execution is relevant.

## Dependencies
- `use std::ops::{CoroutineState, Coroutine}`
- `use std::pin::Pin`
- `use std::thread`
- `#![feature(coroutines, coroutine_trait, stmt_expr_attributes)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- Coroutine lowering is sensitive to generator witness layout, drop tracking, resume types, and feature-gate changes.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
