# Research: sources/rust/tests/ui/coherence/orphan-check-error-reporting-ty-var.rs

## Purpose
This Rust UI test covers orphan-rule and foreign-impl coherence diagnostics. It is a diagnostic regression fixture centered on `main`, `MyTrait`, `Item` and expects diagnostics such as `only traits defined in the current crate can be implemented for arbitrary types`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `MyTrait`, `Item`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `MyTrait for Vec<K1>`, `From<Vec<K2>> for <Vec<K2> as MyTrait>::Item`.

## Control Flow
The file is mostly declarative: traits, types, and impl blocks create obligations, overlap candidates, or signature comparisons. Coherence and trait checking run over those declarations before `main` does anything meaningful.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; rustc trait solving, coherence, orphan-check, and diagnostics machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `only traits defined in the current crate can be implemented for arbitrary types`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; trait solver or orphan-rule changes may make impls overlap, stop overlapping, or report different primary obligations.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Expected errors: 1 unique diagnostic tokens, including `only traits defined in the current crate can be implemented for arbitrary types`.
