# Research: sources/rust/tests/ui/suggestions/lifetimes/missing-lifetimes-in-signature.rs

## Purpose
This Rust UI fixture covers lifetime-related compiler suggestion diagnostics. It is a diagnostic test centered on `get`, `foo`, `bar`, `baz`, `Get`, `Foo` and expects diagnostics such as `hidden type for `impl FnOnce()` captures lifetime`, `the parameter type `G` may not live long enough`, `undeclared lifetime name `'a``.

## Important APIs/Data Structures
- Functions and methods declared in the test: `get`, `foo`, `bar`, `baz`, `qux`, `bat`, `bak`, `ok`, `ok2`, `main`.
- Local types, traits, aliases, or unions: `Get`, `Foo`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Get<usize> for Foo`, `FnOnce() where G: Get<T>,`, `FnOnce() + '_ where G: Get<T>,`, `Foo`, `FnOnce() + '_`, `FnOnce() + '_ + 'a where G: Get<T>,`, `FnOnce() + 'a where G: Get<T>,`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Diagnostic matching integrates with inline `//~` annotations for `hidden type for `impl FnOnce()` captures lifetime`, `the parameter type `G` may not live long enough`, `undeclared lifetime name `'a``, `explicit lifetime required`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: none; default UI compile behavior applies. Expected errors: 4 unique diagnostic tokens, including `hidden type for `impl FnOnce()` captures lifetime`, `the parameter type `G` may not live long enough`, `undeclared lifetime name `'a``, `explicit lifetime required`.
