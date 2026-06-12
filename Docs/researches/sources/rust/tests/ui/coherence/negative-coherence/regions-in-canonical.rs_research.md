# Research: sources/rust/tests/ui/coherence/negative-coherence/regions-in-canonical.rs

## Purpose
This Rust UI test covers negative reasoning in trait coherence overlap checks. It is a compile-pass/run-pass regression fixture centered on `main`, `A`, `C`, `W` and primarily validates successful compilation or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `A`, `C`, `W`.
- Constants and statics: `CONST`.
- Macro definitions: No named items in this category.
- Impl blocks under test: `C for T where T: A<"">`, `C for W<T>`, `!A<CONST> for W<T>`.

## Control Flow
The file is mostly declarative: traits, types, and impl blocks create obligations, overlap candidates, or signature comparisons. Coherence and trait checking run over those declarations before `main` does anything meaningful.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; nightly feature gates: adt_const_params, unsized_const_params, with_negative_coherence, negative_impls; rustc trait solving, coherence, orphan-check, and diagnostics machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `check-pass`.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; trait solver or orphan-rule changes may make impls overlap, stop overlapping, or report different primary obligations.

## Test/Build Signals
Compiletest directives: `check-pass`. Feature gates: `adt_const_params`, `unsized_const_params`, `with_negative_coherence`, `negative_impls`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
