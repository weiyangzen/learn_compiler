# Research: sources/rust/tests/ui/suggestions/impl-trait-missing-lifetime-gated.rs

## Purpose
This Rust UI fixture covers impl Trait, trait-object, and lifetime suggestion diagnostics. It is a diagnostic test centered on `f`, `g`, `h`, `i`, `Foo` and expects diagnostics such as `anonymous lifetimes in `impl Trait` are unstable`, `missing lifetime specifier`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `f`, `g`, `h`, `i`, `next`, `resolved_anonymous`, `main`.
- Local types, traits, aliases, or unions: `Foo`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Iterator<Item = &()>)`, `Iterator<Item = &()>) -> Option<&()>`, `Iterator<Item = &'_ ()>)`, `Iterator<Item = &'_ ()>) -> Option<&'_ ()>`, `Foo)`, `Foo) -> Option<&()>`, `Foo<>)`, `Foo<>) -> Option<&()>`, `Foo<()>)`, `Foo<()>) -> Option<&()>`, plus 1 more.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `edition:2021`. Diagnostic matching integrates with inline `//~` annotations for `anonymous lifetimes in `impl Trait` are unstable`, `missing lifetime specifier`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: `edition:2021`. Expected errors: 2 unique diagnostic tokens, including `anonymous lifetimes in `impl Trait` are unstable`, `missing lifetime specifier`.
