# Research: sources/rust/tests/ui/coroutine/const_gen_fn.rs

## Purpose
This UI test provides coroutine/generator UI coverage for const gen fn. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn main`, `static/const gen`, `static/const async`.
- Notable attributes/features: none declared in this source.
- Test expectation surface: `negative UI diagnostics` with 4 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, coroutine closure or block, async/await path, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `#![feature(gen_blocks)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.
- Coroutine lowering is sensitive to generator witness layout, drop tracking, resume types, and feature-gate changes.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Inline diagnostic annotations: 4 marker(s), including ~^ ERROR functions cannot be both \`const\` and \`gen\`; ~^^ ERROR \`gen\` fn bodies are not allowed in constant functions; ~^ ERROR functions cannot be both \`const\` and \`async gen\`; ~^^ ERROR \`async gen\` fn bodies are not allowed in constant functions.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
