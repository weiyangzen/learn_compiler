# Research: sources/rust/tests/ui/coherence/orphan-check-projections-not-covering.rs

## Purpose
This Rust UI test covers orphan-rule and foreign-impl coherence diagnostics. It is a compile-pass/run-pass regression fixture centered on `Identity`, `Local`, `Deferred`, `Output` and expects warnings such as `type parameter `T` must be covered by another type`, `this was previously accepted by the compiler`.

## Important APIs/Data Structures
- Functions and methods declared in the test: No named items in this category.
- Local types, traits, aliases, or unions: `Identity`, `Local`, `Deferred`, `Output`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Identity for T`, `foreign::Trait0<Local, T, ()> for <T as Identity>::Output`, `foreign::Trait0<<T as Identity>::Output, Local, T> for Option<T>`, `foreign::Trait1<Local, T> for <T as Deferred>::Output`.

## Control Flow
The file is mostly declarative: traits, types, and impl blocks create obligations, overlap candidates, or signature comparisons. Coherence and trait checking run over those declarations before `main` does anything meaningful.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; expected diagnostic annotations in `//~` comments; rustc trait solving, coherence, orphan-check, and diagnostics machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `revisions: classic next`, `[next] compile-flags: -Znext-solver`, `check-pass`, `compile-flags: --crate-type=lib`, `aux-crate:foreign=parametrized-trait.rs`, `edition:2021`. Revision-specific expectations are used for `classic`, `next`. Rustc invocation integration is visible through `[next] compile-flags: -Znext-solver`, `compile-flags: --crate-type=lib`.

## Risks
lint level or warning wording drift can change expected output; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; trait solver or orphan-rule changes may make impls overlap, stop overlapping, or report different primary obligations.

## Test/Build Signals
Compiletest directives: `revisions: classic next`, `[next] compile-flags: -Znext-solver`, `check-pass`, `compile-flags: --crate-type=lib`, `aux-crate:foreign=parametrized-trait.rs`, `edition:2021`. Rustc/environment flags: `[next] compile-flags: -Znext-solver`, `compile-flags: --crate-type=lib`. Expected warnings: 2 unique diagnostic tokens, including `type parameter `T` must be covered by another type`, `this was previously accepted by the compiler`.
