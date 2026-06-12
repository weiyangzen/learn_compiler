# Research: sources/rust/tests/ui/coroutine/metadata-sufficient-for-layout.rs

## Purpose
This UI test provides coroutine/generator UI coverage for metadata sufficient for layout. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn f`, `fn main`, `type F`, `static/const A`.
- Notable attributes/features: `define_opaque(F)`.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, match/branching behavior, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `extern crate metadata_sufficient_for_layout`
- `use std::ops::Coroutine`
- `#![feature(type_alias_impl_trait, rustc_attrs)]`
- `#![feature(coroutine_trait)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- Cross-crate metadata expectations can break when crate names, auxiliary build modes, or exported item visibility change.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
