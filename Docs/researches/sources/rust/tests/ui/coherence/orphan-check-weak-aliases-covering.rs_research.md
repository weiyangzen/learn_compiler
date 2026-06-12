# Research: sources/rust/tests/ui/coherence/orphan-check-weak-aliases-covering.rs

## Purpose
This Rust UI test covers orphan-rule and foreign-impl coherence diagnostics. It is a compile-pass/run-pass regression fixture centered on `main`, `Local`, `LocalWrapper`, `Alias` and primarily validates successful compilation or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `Local`, `LocalWrapper`, `Alias`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `foreign::Trait1<Local, T> for Alias<T>`.

## Control Flow
The file is mostly declarative: traits, types, and impl blocks create obligations, overlap candidates, or signature comparisons. Coherence and trait checking run over those declarations before `main` does anything meaningful.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; nightly feature gates: lazy_type_alias; rustc trait solving, coherence, orphan-check, and diagnostics machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `check-pass`, `revisions: classic next`, `[next] compile-flags: -Znext-solver`, `aux-crate:foreign=parametrized-trait.rs`, `edition:2021`. Revision-specific expectations are used for `classic`, `next`. Rustc invocation integration is visible through `[next] compile-flags: -Znext-solver`.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; trait solver or orphan-rule changes may make impls overlap, stop overlapping, or report different primary obligations.

## Test/Build Signals
Compiletest directives: `check-pass`, `revisions: classic next`, `[next] compile-flags: -Znext-solver`, `aux-crate:foreign=parametrized-trait.rs`, `edition:2021`. Feature gates: `lazy_type_alias`. Rustc/environment flags: `[next] compile-flags: -Znext-solver`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
