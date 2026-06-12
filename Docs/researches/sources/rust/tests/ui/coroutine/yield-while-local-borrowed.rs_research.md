# Research: sources/rust/tests/ui/coroutine/yield-while-local-borrowed.rs

## Purpose
This UI test provides coroutine/generator UI coverage for yield while local borrowed. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn borrow_local_inline`, `fn borrow_local_inline_done`, `fn borrow_local`, `fn main`.
- Notable attributes/features: `coroutine`.
- Test expectation surface: `negative UI diagnostics` with 2 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, coroutine closure or block.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `use std::cell::Cell`
- `use std::ops::{Coroutine, CoroutineState}`
- `use std::pin::Pin`
- `#![feature(coroutines, coroutine_trait, stmt_expr_attributes)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.
- Coroutine lowering is sensitive to generator witness layout, drop tracking, resume types, and feature-gate changes.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Inline diagnostic annotations: 2 marker(s), including ~^ ERROR borrow may still be in use when coroutine yields; ~^ ERROR borrow may still be in use when coroutine yields.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
