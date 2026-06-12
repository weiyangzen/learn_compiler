# Research: sources/rust/tests/ui/contracts/internal_machinery/internal-feature-gating.rs

## Purpose
This UI test provides contracts feature UI coverage for internal feature gating. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn main`, `fn identity_1`, `fn identity_2`.
- Notable attributes/features: none declared in this source.
- Test expectation surface: `negative UI diagnostics` with 5 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, match/branching behavior.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- No explicit external crate, auxiliary build, or non-default harness dependency was detected in the listed source.

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises parser, feature gating, AST/lowering, and runtime-check machinery for contract attributes.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.
- Contract tests depend on experimental attribute parsing/lowering; feature gate churn can change both acceptance and diagnostics.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Inline diagnostic annotations: 5 marker(s), including ~^ ERROR use of unstable library feature \`contracts_internals\`; ~^ ERROR use of unstable library feature \`contracts_internals\`; ~^ ERROR use of unstable library feature \`contracts_internals\`; ~^ ERROR contract internal machinery is for internal use only.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
