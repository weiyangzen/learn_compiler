# Research: sources/rust/tests/ui/suggestions/impl-trait-missing-lifetime.rs

## Purpose
This Rust UI fixture covers impl Trait, trait-object, and lifetime suggestion diagnostics. It is a diagnostic test centered on `f`, `g`, `h`, `i` and expects diagnostics such as `missing lifetime specifier`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `f`, `g`, `h`, `i`, `main`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Iterator<Item = &'_ ()>)`, `Iterator<Item = &'_ ()>) -> Option<&'_ ()>`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; nightly feature gates: anonymous_lifetime_in_impl_trait; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `edition:2021`. Diagnostic matching integrates with inline `//~` annotations for `missing lifetime specifier`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: `edition:2021`. Feature gates: `anonymous_lifetime_in_impl_trait`. Expected errors: 1 unique diagnostic tokens, including `missing lifetime specifier`.
