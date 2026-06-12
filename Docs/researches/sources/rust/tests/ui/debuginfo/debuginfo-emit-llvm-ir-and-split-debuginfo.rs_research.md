# Research: sources/rust/tests/ui/debuginfo/debuginfo-emit-llvm-ir-and-split-debuginfo.rs

## Purpose
This UI test provides debug-info UI coverage for debuginfo emit llvm ir and split debuginfo. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: none declared in this source.
- Notable attributes/features: none declared in this source.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: match/branching behavior.
- Top-level items and attributes drive the test; diagnostics can be emitted before runtime execution is relevant.

## Dependencies
- `#![crate_type="rlib"]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises debuginfo codegen flags and emitted IR/debug metadata behavior.

## Risks
- Coroutine lowering is sensitive to generator witness layout, drop tracking, resume types, and feature-gate changes.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
