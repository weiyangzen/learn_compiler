# Research: sources/rust/tests/ui/crate-loading/crateresolve1.rs

## Purpose
This UI test provides crate loading UI coverage for crateresolve1. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn main`.
- Notable attributes/features: none declared in this source.
- Test expectation surface: `negative UI diagnostics` with 2 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, match/branching behavior.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `extern crate crateresolve1`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises crate resolution, linker metadata, target library lookup, or proc-macro loading.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.
- Cross-crate metadata expectations can break when crate names, auxiliary build modes, or exported item visibility change.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Inline diagnostic annotations: 2 marker(s), including NOTE: This test is duplicated at \`tests/ui/error-codes/E0464.rs\` and \`E0523.rs\`.; ~^ ERROR multiple candidates for \`rlib\` dependency \`crateresolve1\` found.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
