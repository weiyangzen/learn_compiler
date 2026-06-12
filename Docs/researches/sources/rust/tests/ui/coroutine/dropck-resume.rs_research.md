# Research: sources/rust/tests/ui/coroutine/dropck-resume.rs

## Purpose
This UI test provides coroutine/generator UI coverage for dropck resume. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn drop`, `fn drop_using_coroutine`, `fn main`, `struct SetToNone`, `impl Drop for SetToNone<'a, 'b>`.
- Notable attributes/features: `coroutine`.
- Test expectation surface: `negative UI diagnostics` with 1 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, coroutine closure or block, match/branching behavior, trait resolution path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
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
- Inline diagnostic annotations: 1 marker(s), including ~^ ERROR cannot borrow \`y\` as immutable because it is also borrowed as mutable.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
