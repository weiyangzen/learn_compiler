# Research: sources/rust/tests/ui/coherence/negative-coherence-considering-regions.rs

## Purpose
This Rust UI test covers negative reasoning in trait coherence overlap checks. It is a compile-pass/run-pass regression fixture centered on `main`, `Foo`, `Bar` and primarily validates successful compilation or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `Foo`, `Bar`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `!Foo for &'static T`, `Bar for T where T: Foo`, `Bar for &T`, `Bar for &'static T`.

## Control Flow
The file is mostly declarative: traits, types, and impl blocks create obligations, overlap candidates, or signature comparisons. Coherence and trait checking run over those declarations before `main` does anything meaningful.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; nightly feature gates: negative_impls, with_negative_coherence; rustc trait solving, coherence, orphan-check, and diagnostics machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `revisions: any_lt static_lt`, `[static_lt] check-pass`. Revision-specific expectations are used for `any_lt`, `static_lt`.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; trait solver or orphan-rule changes may make impls overlap, stop overlapping, or report different primary obligations.

## Test/Build Signals
Compiletest directives: `revisions: any_lt static_lt`, `[static_lt] check-pass`. Feature gates: `negative_impls`, `with_negative_coherence`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
