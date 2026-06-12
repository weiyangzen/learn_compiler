# Research: sources/rust/tests/ui/coroutine/yield-while-iterating.rs

## Purpose
This UI test provides coroutine/generator UI coverage for yield while iterating. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn yield_during_iter_owned_data`, `fn yield_during_iter_borrowed_slice`, `fn yield_during_iter_borrowed_slice_2`, `fn yield_during_iter_borrowed_slice_3`, `fn yield_during_iter_borrowed_slice_4`, `fn yield_during_range_iter`, `fn main`.
- Notable attributes/features: `coroutine`.
- Test expectation surface: `negative UI diagnostics` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, coroutine closure or block, match/branching behavior.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `use std::ops::{CoroutineState, Coroutine}`
- `use std::cell::Cell`
- `use std::pin::Pin`
- `#![feature(coroutines, coroutine_trait, stmt_expr_attributes)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- Coroutine lowering is sensitive to generator witness layout, drop tracking, resume types, and feature-gate changes.

## Test/build signals
- Expected mode: negative UI diagnostics.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
