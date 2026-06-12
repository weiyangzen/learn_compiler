# Research: sources/rust/tests/ui/suggestions/suggest-imm-mut-trait-implementations.rs

## Purpose
This Rust UI fixture covers borrow/reference adjustment suggestion diagnostics. It is a diagnostic test centered on `foo`, `main`, `Trait`, `A`, `B`, `C` and expects diagnostics such as `the trait bound `A: Trait` is not satisfied`, `the trait bound `B: Trait` is not satisfied`, `the trait bound `C: Trait` is not satisfied`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `foo`, `main`.
- Local types, traits, aliases, or unions: `Trait`, `A`, `B`, `C`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Trait for &A`, `Trait for &mut A`, `Trait for &B`, `Trait for &mut C`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Diagnostic matching integrates with inline `//~` annotations for `the trait bound `A: Trait` is not satisfied`, `the trait bound `B: Trait` is not satisfied`, `the trait bound `C: Trait` is not satisfied`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: none; default UI compile behavior applies. Expected errors: 3 unique diagnostic tokens, including `the trait bound `A: Trait` is not satisfied`, `the trait bound `B: Trait` is not satisfied`, `the trait bound `C: Trait` is not satisfied`.
