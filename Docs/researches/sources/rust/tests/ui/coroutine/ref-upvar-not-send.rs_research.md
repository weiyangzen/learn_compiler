# Research: sources/rust/tests/ui/coroutine/ref-upvar-not-send.rs

## Purpose
This UI test provides coroutine/generator UI coverage for ref upvar not send. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn assert_send`, `fn main`.
- Notable attributes/features: `coroutine`.
- Test expectation surface: `negative UI diagnostics` with 12 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, coroutine closure or block, match/branching behavior.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `#![feature(coroutines, stmt_expr_attributes)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.
- Coroutine lowering is sensitive to generator witness layout, drop tracking, resume types, and feature-gate changes.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Inline diagnostic annotations: 12 marker(s), including ~^ NOTE required by a bound in \`assert_send\`; ~| NOTE required by this bound in \`assert_send\`; ~| NOTE required by a bound in \`assert_send\`; ~| NOTE required by this bound in \`assert_send\`.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
