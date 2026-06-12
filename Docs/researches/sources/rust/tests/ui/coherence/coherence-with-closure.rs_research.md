# Research: sources/rust/tests/ui/coherence/coherence-with-closure.rs

## Purpose
This Rust UI test covers trait implementation coherence and overlap diagnostics. It is a diagnostic regression fixture centered on `defining_use`, `main`, `Wrapper`, `Trait`, `OpaqueClosure` and expects diagnostics such as `conflicting implementations of trait `Trait` for type`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `defining_use`, `main`.
- Local types, traits, aliases, or unions: `Wrapper`, `Trait`, `OpaqueClosure`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Trait for Wrapper<OpaqueClosure>`, `Trait for Wrapper<T>`.

## Control Flow
The file is mostly declarative: traits, types, and impl blocks create obligations, overlap candidates, or signature comparisons. Coherence and trait checking run over those declarations before `main` does anything meaningful.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; nightly feature gates: type_alias_impl_trait; rustc trait solving, coherence, orphan-check, and diagnostics machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `conflicting implementations of trait `Trait` for type`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; trait solver or orphan-rule changes may make impls overlap, stop overlapping, or report different primary obligations.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Feature gates: `type_alias_impl_trait`. Expected errors: 1 unique diagnostic tokens, including `conflicting implementations of trait `Trait` for type`.
