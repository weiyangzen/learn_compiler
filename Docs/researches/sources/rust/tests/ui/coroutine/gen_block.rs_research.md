# Research: sources/rust/tests/ui/coroutine/gen_block.rs

## Purpose
This UI test provides coroutine/generator UI coverage for gen block. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn main`.
- Notable attributes/features: `coroutine`.
- Test expectation surface: `negative UI diagnostics` with 10 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, coroutine closure or block.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `#![cfg_attr(e2024, feature(gen_blocks))]`
- `#![feature(stmt_expr_attributes)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.
- Coroutine lowering is sensitive to generator witness layout, drop tracking, resume types, and feature-gate changes.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Harness directives: [none]~^ ERROR: cannot find; [e2024]~^^ ERROR: type annotations needed; [none]~^ ERROR: found reserved keyword \`yield\`; [none]~| ERROR: cannot find; [none]~^ ERROR: cannot find; [none]~^ ERROR yield syntax is experimental; [none]~^^ ERROR yield syntax is experimental.
- Inline diagnostic annotations: 10 marker(s), including [none]~^ ERROR: cannot find; [e2024]~^^ ERROR: type annotations needed; [none]~^ ERROR: found reserved keyword \`yield\`; [none]~| ERROR: cannot find.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
