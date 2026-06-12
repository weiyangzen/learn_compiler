# Research: sources/rust/tests/ui/suggestions/wrap-dyn-in-suggestion-issue-120223.rs

## Purpose
This Rust UI fixture covers compiler diagnostic suggestion behavior. It is a diagnostic test centered on `dyn_func`, `method`, `main`, `Trait` and expects diagnostics such as `may not live long enough`, `no method named `method` found for type parameter `T``, `the size for values of type `T` cannot be known at compilation time`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `dyn_func`, `method`, `main`.
- Local types, traits, aliases, or unions: `Trait`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `FnOnce(T) -> dyn Future<Output = ()>, ) -> Box<dyn FnOnce(T) -> dyn Future<Output = ()>>`, `Trait for fn()`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: `std::future::Future`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Diagnostic matching integrates with inline `//~` annotations for `may not live long enough`, `no method named `method` found for type parameter `T``, `the size for values of type `T` cannot be known at compilation time`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: none; default UI compile behavior applies. Expected errors: 3 unique diagnostic tokens, including `may not live long enough`, `no method named `method` found for type parameter `T``, `the size for values of type `T` cannot be known at compilation time`.
