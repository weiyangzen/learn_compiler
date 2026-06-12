# Research: sources/rust/tests/ui/coherence/incoherent-even-though-we-fulfill.rs

## Purpose
This Rust UI test covers trait implementation coherence and overlap diagnostics. It is a diagnostic regression fixture centered on `main`, `Mirror`, `Foo`, `Assoc` and expects diagnostics such as `conflicting implementations of trait `Foo` for type `()``.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `Mirror`, `Foo`, `Assoc`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Mirror for T`, `Foo for T where (): Mirror<Assoc = T>`, `Foo for T where T: Iterator`.

## Control Flow
The file is mostly declarative: traits, types, and impl blocks create obligations, overlap candidates, or signature comparisons. Coherence and trait checking run over those declarations before `main` does anything meaningful.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; rustc trait solving, coherence, orphan-check, and diagnostics machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `conflicting implementations of trait `Foo` for type `()``.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; trait solver or orphan-rule changes may make impls overlap, stop overlapping, or report different primary obligations.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Expected errors: 1 unique diagnostic tokens, including `conflicting implementations of trait `Foo` for type `()``.
