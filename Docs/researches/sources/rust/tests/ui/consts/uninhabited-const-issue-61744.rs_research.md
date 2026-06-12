# Research: sources/rust/tests/ui/consts/uninhabited-const-issue-61744.rs

## Purpose
This UI test provides const/CTFE UI coverage for uninhabited const issue 61744. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn fake_type`, `fn hint_unreachable`, `fn main`, `trait Const`, `static/const unsafe`, `static/const CONSTANT`, `impl Const for T`.
- Notable attributes/features: none declared in this source.
- Test expectation surface: `negative UI diagnostics` with 2 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, match/branching behavior, unsafe operation path, trait resolution path, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- No explicit external crate, auxiliary build, or non-default harness dependency was detected in the listed source.

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises const checking, CTFE, promotion, or static initialization paths in rustc.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.
- Unsafe, lang-item, or raw memory constructs make this sensitive to validity, layout, and CTFE rule changes.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Inline diagnostic annotations: 2 marker(s), including @ dont-require-annotations: NOTE; ~^ NOTE evaluation of \`<i32 as Const>::CONSTANT\` failed inside this call.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
