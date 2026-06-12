# Research: sources/rust/tests/ui/coroutine/smoke-resume-args.rs

## Purpose
This UI test provides coroutine/generator UI coverage for smoke resume args. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn drain`, `fn drop`, `fn expect_drops`, `fn main`, `struct DropMe`, `static/const DROPS`, `impl Drop for DropMe`.
- Notable attributes/features: `derive(Debug, PartialEq)`, `coroutine`, `allow(unreachable_code)`, `allow(unused_assignments, unused_variables)`.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, coroutine closure or block, match/branching behavior, trait resolution path, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `use std::fmt::Debug`
- `use std::ops::{
    Coroutine,
    CoroutineState::{self, *},
}`
- `use std::pin::Pin`
- `use std::sync::atomic::{AtomicUsize, Ordering}`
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
