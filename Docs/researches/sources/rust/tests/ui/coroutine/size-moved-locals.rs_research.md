# Research: sources/rust/tests/ui/coroutine/size-moved-locals.rs

## Purpose
This UI test provides coroutine/generator UI coverage for size moved locals. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn drop`, `fn move_before_yield`, `fn noop`, `fn move_before_yield_with_noop`, `fn overlap_move_points`, `fn overlap_x_and_y`, `fn main`, `struct Foo`, `static/const FOO_SIZE`, `impl Drop for Foo`.
- Notable attributes/features: `allow(dead_code)`, `coroutine`.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, coroutine closure or block, match/branching behavior, panic/unwind path, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `use std::ops::Coroutine`
- `#![feature(coroutines, coroutine_trait)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- Coroutine lowering is sensitive to generator witness layout, drop tracking, resume types, and feature-gate changes.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
