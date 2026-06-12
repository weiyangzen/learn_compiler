# Research: sources/rust/tests/ui/cross-crate/reexported-static-methods-cross-crate.rs

## Purpose
This UI test provides cross-crate UI coverage for reexported static methods cross crate. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn main`.
- Notable attributes/features: none declared in this source.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `extern crate reexported_static_methods`
- `use reexported_static_methods::Foo`
- `use reexported_static_methods::Baz`
- `use reexported_static_methods::Boz`
- `use reexported_static_methods::Bort`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises metadata serialization/deserialization and item visibility across crate boundaries.

## Risks
- Cross-crate metadata expectations can break when crate names, auxiliary build modes, or exported item visibility change.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
