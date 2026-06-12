# Research: sources/rust/tests/ui/consts/trait_alias.rs

## Purpose
This UI test provides const/CTFE UI coverage for trait alias. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn bar`, `fn baz`, `fn foo`, `fn main`, `static/const trait`, `static/const fn`, `static/const _`, `impl const Bar for ()`, `impl const Baz for ()`.
- Notable attributes/features: `cfg(any(fail, next_fail))`.
- Test expectation surface: `negative UI diagnostics` with 1 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, match/branching behavior, trait resolution path, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `#![feature(trait_alias, const_trait_impl)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises const checking, CTFE, promotion, or static initialization paths in rustc.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Harness directives: [fail,next_fail]~^ ERROR: the trait bound \`T: [const] Baz\` is not satisfied.
- Inline diagnostic annotations: 1 marker(s), including [fail,next_fail]~^ ERROR: the trait bound \`T: [const] Baz\` is not satisfied.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
