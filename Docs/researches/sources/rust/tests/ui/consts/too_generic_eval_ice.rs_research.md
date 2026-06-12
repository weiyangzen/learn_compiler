# Research: sources/rust/tests/ui/consts/too_generic_eval_ice.rs

## Purpose
This UI test provides const/CTFE UI coverage for too generic eval ice. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn crash`, `fn main`, `struct Foo`, `static/const HOST_SIZE`, `impl Foo<A, B>`.
- Notable attributes/features: none declared in this source.
- Test expectation surface: `negative UI diagnostics` with 5 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, trait resolution path, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- No explicit external crate, auxiliary build, or non-default harness dependency was detected in the listed source.

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises const checking, CTFE, promotion, or static initialization paths in rustc.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Harness directives: [current]~^ ERROR constant expression depends on a generic parameter; [current]~| ERROR constant expression depends on a generic parameter; [current]~| ERROR constant expression depends on a generic parameter; [current]~| ERROR can't compare \`[{integer}; Self::HOST_SIZE]\` with \`[{integer}; 0]\`; [next]~^^^^^ ERROR type annotations needed.
- Inline diagnostic annotations: 5 marker(s), including [current]~^ ERROR constant expression depends on a generic parameter; [current]~| ERROR constant expression depends on a generic parameter; [current]~| ERROR constant expression depends on a generic parameter; [current]~| ERROR can't compare \`[{integer}; Self::HOST_SIZE]\` with \`[{integer}; 0]\`.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
