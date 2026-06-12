# Research: sources/rust/tests/ui/coroutine/async_gen_fn.rs

## Purpose
This UI test provides coroutine/generator UI coverage for async gen fn. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn main`.
- Notable attributes/features: none declared in this source.
- Test expectation surface: `negative UI diagnostics` with 4 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, coroutine closure or block, async/await path, unsafe operation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- No explicit external crate, auxiliary build, or non-default harness dependency was detected in the listed source.

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises coroutine syntax, generator lowering, trait obligations, layout, borrow checking, and drop elaboration.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.
- Unsafe, lang-item, or raw memory constructs make this sensitive to validity, layout, and CTFE rule changes.
- Coroutine lowering is sensitive to generator witness layout, drop tracking, resume types, and feature-gate changes.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Harness directives: [e2015]~^ ERROR: \`async fn\` is not permitted in Rust 2015; [e2015]~| ERROR: expected one of \`extern\`, \`fn\`, \`safe\`, or \`unsafe\`, found \`gen\`; [mid]~^^^ ERROR: expected one of \`extern\`, \`fn\`, \`safe\`, or \`unsafe\`, found \`gen\`; [e2024]~^^^^ ERROR: gen blocks are experimental.
- Inline diagnostic annotations: 4 marker(s), including [e2015]~^ ERROR: \`async fn\` is not permitted in Rust 2015; [e2015]~| ERROR: expected one of \`extern\`, \`fn\`, \`safe\`, or \`unsafe\`, found \`gen\`; [mid]~^^^ ERROR: expected one of \`extern\`, \`fn\`, \`safe\`, or \`unsafe\`, found \`gen\`; [e2024]~^^^^ ERROR: gen blocks are experimental.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
