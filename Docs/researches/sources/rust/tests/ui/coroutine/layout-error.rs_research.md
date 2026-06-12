# Research: sources/rust/tests/ui/coroutine/layout-error.rs

## Purpose
This UI test provides coroutine/generator UI coverage for layout error. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn new`, `fn spawn`, `fn foo`, `fn cb`, `fn main`, `struct Task`, `type F`, `static/const fn`, `static/const POOL`, `impl Task<F>`.
- Notable attributes/features: `define_opaque(F)`.
- Test expectation surface: `negative UI diagnostics` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, async/await path, match/branching behavior, trait resolution path, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `use std::future::Future`
- `#![feature(type_alias_impl_trait)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- The main risk is silent drift in compiler UI behavior if directives or expected diagnostics stop matching the source intent.

## Test/build signals
- Expected mode: negative UI diagnostics.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
