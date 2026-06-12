# Research: sources/rust/tests/ui/coherence/orphan-check-diagnostics.rs

## Purpose
This Rust UI test covers orphan-rule and foreign-impl coherence diagnostics. It is a diagnostic regression fixture centered on `dummy`, `main`, `LocalTrait` and expects diagnostics such as `type parameter `T` must be used as the type parameter for some local type`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `dummy`, `main`.
- Local types, traits, aliases, or unions: `LocalTrait`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `RemoteTrait for T where T: LocalTrait`.

## Control Flow
The file is mostly declarative: traits, types, and impl blocks create obligations, overlap candidates, or signature comparisons. Coherence and trait checking run over those declarations before `main` does anything meaningful.

## Dependencies
- Direct imports or extern crates: `orphan_check_diagnostics::RemoteTrait`, `orphan_check_diagnostics`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; expected diagnostic annotations in `//~` comments; auxiliary crates: orphan-check-diagnostics.rs; rustc trait solving, coherence, orphan-check, and diagnostics machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `aux-build:orphan-check-diagnostics.rs`. Auxiliary build integration depends on `orphan-check-diagnostics.rs`. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `type parameter `T` must be used as the type parameter for some local type`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; auxiliary crate changes can alter the visible cross-crate behavior under test; trait solver or orphan-rule changes may make impls overlap, stop overlapping, or report different primary obligations.

## Test/Build Signals
Compiletest directives: `aux-build:orphan-check-diagnostics.rs`. Expected errors: 1 unique diagnostic tokens, including `type parameter `T` must be used as the type parameter for some local type`.
