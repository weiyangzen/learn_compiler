# Research: sources/rust/tests/ui/coroutine/async_gen_fn_iter.rs

## Purpose
This UI test provides coroutine/generator UI coverage for async gen fn iter. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn pause`, `fn one`, `fn two`, `fn async_main`, `fn next`, `fn poll`, `fn main`, `struct Next`, `trait AsyncIterExt`, `type Output`, `impl AsyncIterExt for T`, `impl Future for Next<'s, S> where S: Unpin`.
- Notable attributes/features: none declared in this source.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, coroutine closure or block, async/await path, match/branching behavior, trait resolution path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `use std::pin::{Pin, pin}`
- `use std::task::*`
- `use std::async_iter::AsyncIterator`
- `#![feature(gen_blocks, async_iterator)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- Coroutine lowering is sensitive to generator witness layout, drop tracking, resume types, and feature-gate changes.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
