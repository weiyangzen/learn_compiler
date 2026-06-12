# Research: sources/rust/tests/ui/cross-crate/unit-struct.rs

## Purpose
This UI test provides cross-crate UI coverage for unit struct. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn main`.
- Notable attributes/features: none declared in this source.
- Test expectation surface: `negative UI diagnostics` with 2 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `extern crate xcrate_unit_struct`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises metadata serialization/deserialization and item visibility across crate boundaries.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.
- Cross-crate metadata expectations can break when crate names, auxiliary build modes, or exported item visibility change.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Inline diagnostic annotations: 2 marker(s), including ~^ ERROR expected value, found struct \`xcrate_unit_struct::StructWithFields\`; ~^ ERROR expected value, found struct \`xcrate_unit_struct::StructWithPrivFields\`.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
