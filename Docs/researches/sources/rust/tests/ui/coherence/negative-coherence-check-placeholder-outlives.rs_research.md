# Research: sources/rust/tests/ui/coherence/negative-coherence-check-placeholder-outlives.rs

## Purpose
This Rust UI test covers negative reasoning in trait coherence overlap checks. It is a diagnostic regression fixture centered on `main`, `Wrap`, `Foo`, `Bar` and expects diagnostics such as `conflicting implementations of trait `Bar` for type `Box<_>``.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `Wrap`, `Foo`, `Bar`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `!Foo for Box<T>`, `Bar for T where T: Foo`, `Bar for Box<T>`.

## Control Flow
The file is mostly declarative: traits, types, and impl blocks create obligations, overlap candidates, or signature comparisons. Coherence and trait checking run over those declarations before `main` does anything meaningful.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; nightly feature gates: negative_impls, with_negative_coherence; rustc trait solving, coherence, orphan-check, and diagnostics machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `conflicting implementations of trait `Bar` for type `Box<_>``.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; trait solver or orphan-rule changes may make impls overlap, stop overlapping, or report different primary obligations.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Feature gates: `negative_impls`, `with_negative_coherence`. Expected errors: 1 unique diagnostic tokens, including `conflicting implementations of trait `Bar` for type `Box<_>``.
