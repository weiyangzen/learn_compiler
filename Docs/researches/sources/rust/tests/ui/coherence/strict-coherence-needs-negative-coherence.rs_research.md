# Research: sources/rust/tests/ui/coherence/strict-coherence-needs-negative-coherence.rs

## Purpose
This Rust UI test covers negative reasoning in trait coherence overlap checks. It is a diagnostic regression fixture centered on `main`, `Foo` and expects diagnostics such as `to use `strict_coherence` on this trait, the `with_negative_coherence` feature m`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `Foo`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.

## Control Flow
The file is mostly declarative: traits, types, and impl blocks create obligations, overlap candidates, or signature comparisons. Coherence and trait checking run over those declarations before `main` does anything meaningful.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; nightly feature gates: rustc_attrs; rustc trait solving, coherence, orphan-check, and diagnostics machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `to use `strict_coherence` on this trait, the `with_negative_coherence` feature must be enabled`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; trait solver or orphan-rule changes may make impls overlap, stop overlapping, or report different primary obligations.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Feature gates: `rustc_attrs`. Expected errors: 1 unique diagnostic tokens, including `to use `strict_coherence` on this trait, the `with_negative_coherence` feature must be enabled`.
