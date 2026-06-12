# Research: sources/rust/tests/ui/suggestions/impl-on-dyn-trait-with-implicit-static-bound-needing-more-suggestions.rs

## Purpose
This Rust UI fixture covers compiler diagnostic suggestion behavior. It is a diagnostic test centered on `use_self`, `use_it`, `main`, `OtherTrait`, `ObjectTrait`, `MyTrait` and expects diagnostics such as `cannot return value referencing function parameter `val``, `E0515`, `borrowed data escapes outside of function`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `use_self`, `use_it`, `main`.
- Local types, traits, aliases, or unions: `OtherTrait`, `ObjectTrait`, `MyTrait`, `Bar`, `Assoc`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `OtherTrait<'a> for &'a ()`, `MyTrait for Box<dyn ObjectTrait<Assoc = i32>>`, `Bar for i32`, `OtherTrait<'a>`, `OtherTrait<'a> + 'a`, `MyTrait<'a> for Box<dyn ObjectTrait<Assoc = i32> + 'a>`, `MyTrait for Box<dyn ObjectTrait<Assoc = Box<dyn Bar>>>`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Diagnostic matching integrates with inline `//~` annotations for `cannot return value referencing function parameter `val``, `E0515`, `borrowed data escapes outside of function`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: none; default UI compile behavior applies. Expected errors: 3 unique diagnostic tokens, including `cannot return value referencing function parameter `val``, `E0515`, `borrowed data escapes outside of function`.
