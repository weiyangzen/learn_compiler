# Research: sources/rust/tests/ui/coroutine/auxiliary/metadata-sufficient-for-layout.rs

## Purpose
This UI test provides coroutine/generator UI coverage for metadata sufficient for layout. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn g`.
- Notable attributes/features: `coroutine`.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: coroutine closure or block.
- As an auxiliary crate, control flow is usually reached indirectly when a sibling test imports its exported symbols.

## Dependencies
- `use std::marker::Unpin`
- `use std::ops::Coroutine`
- `#![feature(coroutines, coroutine_trait)]`

## Integration points
- Acts as an auxiliary crate consumed by sibling UI tests through `aux-build` or `extern crate` metadata.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- Coroutine lowering is sensitive to generator witness layout, drop tracking, resume types, and feature-gate changes.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
