# Research: sources/rust/tests/ui/coherence/coherence-with-coroutine.rs

## Purpose
This Rust UI test covers trait implementation coherence and overlap diagnostics. It is a compile-pass/run-pass regression fixture centered on `defining_use`, `main`, `Wrapper`, `Trait`, `OpaqueCoroutine` and primarily validates successful compilation or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `defining_use`, `main`.
- Local types, traits, aliases, or unions: `Wrapper`, `Trait`, `OpaqueCoroutine`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Trait for Wrapper<OpaqueCoroutine>`, `Trait for Wrapper<T>`.

## Control Flow
The file is mostly declarative: traits, types, and impl blocks create obligations, overlap candidates, or signature comparisons. Coherence and trait checking run over those declarations before `main` does anything meaningful.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; nightly feature gates: type_alias_impl_trait, coroutines; rustc trait solving, coherence, orphan-check, and diagnostics machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `revisions: stock specialized`, `[specialized]check-pass`. Revision-specific expectations are used for `stock`, `specialized`.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; trait solver or orphan-rule changes may make impls overlap, stop overlapping, or report different primary obligations.

## Test/Build Signals
Compiletest directives: `revisions: stock specialized`, `[specialized]check-pass`. Feature gates: `type_alias_impl_trait`, `coroutines`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
