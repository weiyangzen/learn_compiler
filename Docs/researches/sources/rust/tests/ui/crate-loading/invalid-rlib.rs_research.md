# Research: sources/rust/tests/ui/crate-loading/invalid-rlib.rs

## Purpose
This UI test provides crate loading UI coverage for invalid rlib. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: none declared in this source.
- Notable attributes/features: none declared in this source.
- Test expectation surface: `negative UI diagnostics` with 1 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: match/branching behavior.
- Top-level items and attributes drive the test; diagnostics can be emitted before runtime execution is relevant.

## Dependencies
- `use ::foo`
- `#![no_std]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises crate resolution, linker metadata, target library lookup, or proc-macro loading.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Inline diagnostic annotations: 1 marker(s), including ~| NOTE failed to mmap file.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
