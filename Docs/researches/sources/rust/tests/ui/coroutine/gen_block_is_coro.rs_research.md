# Research: sources/rust/tests/ui/coroutine/gen_block_is_coro.rs

## Purpose
This UI test provides coroutine/generator UI coverage for gen block is coro. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn foo`, `fn bar`, `fn baz`, `fn main`.
- Notable attributes/features: none declared in this source.
- Test expectation surface: `negative UI diagnostics` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, coroutine closure or block.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `use std::ops::Coroutine`
- `#![feature(coroutines, coroutine_trait, gen_blocks)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- Coroutine lowering is sensitive to generator witness layout, drop tracking, resume types, and feature-gate changes.

## Test/build signals
- Expected mode: negative UI diagnostics.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
