# Research: sources/rust/tests/ui/coherence/occurs-check/opaques.rs

## Purpose
This Rust UI test covers occurs-check handling in coherence obligations. It is a diagnostic regression fixture centered on `cast`, `main`, `Container`, `Trait`, `Alias`, `Assoc` and expects diagnostics such as `conflicting implementations of trait`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `cast`, `main`.
- Local types, traits, aliases, or unions: `Container`, `Trait`, `Alias`, `Assoc`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Trait<T> for T`, `Trait<T> for Alias<T>`.

## Control Flow
The file is mostly declarative: traits, types, and impl blocks create obligations, overlap candidates, or signature comparisons. Coherence and trait checking run over those declarations before `main` does anything meaningful.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; expected diagnostic annotations in `//~` comments; nightly feature gates: type_alias_impl_trait; rustc trait solving, coherence, orphan-check, and diagnostics machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `revisions: current next`, `ignore-compare-mode-next-solver (explicit revisions)`, `[next] compile-flags: -Znext-solver`. Revision-specific expectations are used for `current`, `next`. Rustc invocation integration is visible through `[next] compile-flags: -Znext-solver`. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `conflicting implementations of trait`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; trait solver or orphan-rule changes may make impls overlap, stop overlapping, or report different primary obligations.

## Test/Build Signals
Compiletest directives: `revisions: current next`, `ignore-compare-mode-next-solver (explicit revisions)`, `[next] compile-flags: -Znext-solver`. Feature gates: `type_alias_impl_trait`. Rustc/environment flags: `[next] compile-flags: -Znext-solver`. Expected errors: 1 unique diagnostic tokens, including `conflicting implementations of trait`.
