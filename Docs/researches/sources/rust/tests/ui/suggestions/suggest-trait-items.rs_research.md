# Research: sources/rust/tests/ui/suggestions/suggest-trait-items.rs

## Purpose
This Rust UI fixture covers compiler diagnostic suggestion behavior. It is a diagnostic test centered on `foo`, `bar`, `qux`, `fooo`, `Foo`, `A` and expects diagnostics such as `not all trait items implemented`, `type `Typ` is not a member of trait`, `method `fooo` is not a member of trait`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `foo`, `bar`, `qux`, `fooo`, `barr`, `quux`, `main`.
- Local types, traits, aliases, or unions: `Foo`, `A`, `Bar`, `B`, `Type`, `Typ`.
- Constants and statics: `Const`, `Cnst`.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Foo for A`, `Bar for B`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Diagnostic matching integrates with inline `//~` annotations for `not all trait items implemented`, `type `Typ` is not a member of trait`, `method `fooo` is not a member of trait`, `method `barr` is not a member of trait`, `method `quux` is not a member of trait`, `const `Cnst` is not a member of trait`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: none; default UI compile behavior applies. Expected errors: 6 unique diagnostic tokens, including `not all trait items implemented`, `type `Typ` is not a member of trait`, `method `fooo` is not a member of trait`, `method `barr` is not a member of trait`, `method `quux` is not a member of trait`, `const `Cnst` is not a member of trait`.
