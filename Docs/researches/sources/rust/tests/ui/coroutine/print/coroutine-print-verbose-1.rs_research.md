# Research: sources/rust/tests/ui/coroutine/print/coroutine-print-verbose-1.rs

## Purpose
This UI test provides coroutine/generator UI coverage for coroutine print verbose 1. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn resume`, `fn make_gen1`, `fn require_send`, `fn make_non_send_coroutine`, `fn test1`, `fn make_gen2`, `fn make_non_send_coroutine2`, `fn test2`, `fn main`, `struct Ready`, `type Return`, `type Yield`, `impl Coroutine<()> for Ready<T>`.
- Notable attributes/features: `coroutine`.
- Test expectation surface: `negative UI diagnostics` with 2 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, coroutine closure or block, match/branching behavior, trait resolution path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `use std::{
    cell::RefCell,
    sync::Arc,
    pin::Pin,
    ops::{Coroutine, CoroutineState},
}`
- `#![feature(coroutines, coroutine_trait, stmt_expr_attributes)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.
- Coroutine lowering is sensitive to generator witness layout, drop tracking, resume types, and feature-gate changes.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Inline diagnostic annotations: 2 marker(s), including ~^ ERROR coroutine cannot be sent between threads; ~^ ERROR \`RefCell<i32>\` cannot be shared between threads safely.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
