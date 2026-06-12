# Research: sources/rust/tests/ui/compare-method/bad-self-type.rs

## Purpose
This Rust UI test covers trait method signature compatibility diagnostics. It is a diagnostic regression fixture centered on `main`, `poll`, `foo`, `bar`, `MyFuture`, `T` and expects diagnostics such as `method `poll` has an incompatible type for trait`, `method `foo` has an incompatible type for trait`, `method `bar` has an incompatible type for trait`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`, `poll`, `foo`, `bar`.
- Local types, traits, aliases, or unions: `MyFuture`, `T`, `Output`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Future for MyFuture`, `T for MyFuture`.

## Control Flow
The file is mostly declarative: traits, types, and impl blocks create obligations, overlap candidates, or signature comparisons. Coherence and trait checking run over those declarations before `main` does anything meaningful.

## Dependencies
- Direct imports or extern crates: `std::future::Future`, `std::task::{Context, Poll}`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; rustc trait solving, coherence, orphan-check, and diagnostics machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `method `poll` has an incompatible type for trait`, `method `foo` has an incompatible type for trait`, `method `bar` has an incompatible type for trait`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Expected errors: 3 unique diagnostic tokens, including `method `poll` has an incompatible type for trait`, `method `foo` has an incompatible type for trait`, `method `bar` has an incompatible type for trait`.
