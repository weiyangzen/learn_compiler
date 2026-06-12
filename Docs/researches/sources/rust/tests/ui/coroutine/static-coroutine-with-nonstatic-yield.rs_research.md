# Research: sources/rust/tests/ui/coroutine/static-coroutine-with-nonstatic-yield.rs

## Purpose
This UI test provides coroutine/generator UI coverage for static coroutine with nonstatic yield. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn make_coro`, `fn expand`, `fn extract`, `fn main`, `type Payload`.
- Notable attributes/features: `coroutine`.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, coroutine closure or block, panic/unwind path, unsafe operation path, trait resolution path, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `use std::any::Any`
- `use std::cell::RefCell`
- `use std::ops::{Coroutine, CoroutineState}`
- `use std::pin::Pin`
- `use std::rc::Rc`
- `#![feature(coroutines, coroutine_trait, stmt_expr_attributes)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- Unsafe, lang-item, or raw memory constructs make this sensitive to validity, layout, and CTFE rule changes.
- Coroutine lowering is sensitive to generator witness layout, drop tracking, resume types, and feature-gate changes.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
