# Research: sources/rust/tests/ui/coroutine/clone-impl.rs

## Purpose
This UI test provides coroutine/generator UI coverage for clone impl. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn test1`, `fn test2`, `fn test3_upvars`, `fn test3_witness`, `fn test4`, `fn test5`, `fn check_copy`, `fn check_clone`, `fn main`, `struct NonClone`.
- Notable attributes/features: `coroutine`.
- Test expectation surface: `negative UI diagnostics` with 5 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, coroutine closure or block, match/branching behavior, trait resolution path, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `#![feature(coroutines, coroutine_clone, stmt_expr_attributes)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.
- Coroutine lowering is sensitive to generator witness layout, drop tracking, resume types, and feature-gate changes.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Inline diagnostic annotations: 5 marker(s), including ~^ ERROR the trait bound \`Vec<u32>: Copy\` is not satisfied; ~^ ERROR the trait bound \`Vec<char>: Copy\` is not satisfied; ~^ ERROR the trait bound \`Vec<u32>: Copy\` is not satisfied; ~^ ERROR the trait bound \`NonClone: Copy\` is not satisfied.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
