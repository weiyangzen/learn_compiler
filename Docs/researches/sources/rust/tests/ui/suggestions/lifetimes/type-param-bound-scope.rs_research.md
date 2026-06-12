# Research: sources/rust/tests/ui/suggestions/lifetimes/type-param-bound-scope.rs

## Purpose
This Rust UI fixture covers lifetime-related compiler suggestion diagnostics. It is a diagnostic test centered on `check_bound`, `foo`, `main`, `Inv`, `Trait1`, `Trait2` and expects diagnostics such as `parameter type `Self` may not live long enough`, `parameter type `T` may not live long enough`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `check_bound`, `foo`, `main`.
- Local types, traits, aliases, or unions: `Inv`, `Trait1`, `Trait2`, `Trait3`, `Trait4`, `Trait5`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Trait5<'a> for T`.
- Attributes that shape the test surface: `allow(dead_code)`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `run-rustfix`. Diagnostic matching integrates with inline `//~` annotations for `parameter type `Self` may not live long enough`, `parameter type `T` may not live long enough`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: `run-rustfix`. Expected errors: 2 unique diagnostic tokens, including `parameter type `Self` may not live long enough`, `parameter type `T` may not live long enough`.
