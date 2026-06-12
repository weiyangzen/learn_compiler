# Research: sources/rust/tests/ui/coroutine/drop-tracking-parent-expression.rs

## Purpose
This UI test provides coroutine/generator UI coverage for drop tracking parent expression. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn assert_send`, `fn main`, `fn drop`, `struct Client`, `impl !Sync for Client`, `impl !Send for Client`, `impl Drop for Client`.
- Notable attributes/features: `coroutine`, `derive(Copy, Clone, Default)`, `derive(Default)`, `rustc_insignificant_dtor`.
- Test expectation surface: `negative UI diagnostics` with 7 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, coroutine closure or block, match/branching behavior, macro expansion path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `#![feature(coroutines, negative_impls, rustc_attrs, stmt_expr_attributes)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.
- Coroutine lowering is sensitive to generator witness layout, drop tracking, resume types, and feature-gate changes.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Inline diagnostic annotations: 7 marker(s), including @ dont-require-annotations: NOTE; ~^ NOTE \`significant_drop::Client\` which is not \`Send\`; ~| NOTE \`insignificant_dtor::Client\` which is not \`Send\`; ~| NOTE \`derived_drop::Client\` which is not \`Send\`.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
