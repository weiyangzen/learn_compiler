# Research: sources/rust/tests/ui/coherence/orphan-check-weak-aliases-not-covering.rs

## Purpose
This Rust UI test covers orphan-rule and foreign-impl coherence diagnostics. It is a diagnostic regression fixture centered on `main`, `Local`, `Identity` and expects diagnostics such as `type parameter `T` must be covered by another type`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `Local`, `Identity`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `foreign::Trait1<Local, T> for Identity<T>`.

## Control Flow
The file is mostly declarative: traits, types, and impl blocks create obligations, overlap candidates, or signature comparisons. Coherence and trait checking run over those declarations before `main` does anything meaningful.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; expected diagnostic annotations in `//~` comments; nightly feature gates: lazy_type_alias; rustc trait solving, coherence, orphan-check, and diagnostics machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `aux-crate:foreign=parametrized-trait.rs`, `edition:2021`. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `type parameter `T` must be covered by another type`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; trait solver or orphan-rule changes may make impls overlap, stop overlapping, or report different primary obligations.

## Test/Build Signals
Compiletest directives: `aux-crate:foreign=parametrized-trait.rs`, `edition:2021`. Feature gates: `lazy_type_alias`. Expected errors: 1 unique diagnostic tokens, including `type parameter `T` must be covered by another type`.
