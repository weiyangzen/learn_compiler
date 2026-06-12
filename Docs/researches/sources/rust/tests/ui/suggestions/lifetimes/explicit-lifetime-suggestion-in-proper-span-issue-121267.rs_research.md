# Research: sources/rust/tests/ui/suggestions/lifetimes/explicit-lifetime-suggestion-in-proper-span-issue-121267.rs

## Purpose
This Rust UI fixture covers lifetime-related compiler suggestion diagnostics. It is a diagnostic test centered on `main`, `foo`, `bar`, `Foo` and expects diagnostics such as `hidden type for `impl Iterator<Item = i32>` captures lifetime that does not appear in boun`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`, `foo`, `bar`.
- Local types, traits, aliases, or unions: `Foo`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Iterator<Item = i32>`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `edition:2015..2021`. Diagnostic matching integrates with inline `//~` annotations for `hidden type for `impl Iterator<Item = i32>` captures lifetime that does not appear in bounds`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: `edition:2015..2021`. Expected errors: 1 unique diagnostic tokens, including `hidden type for `impl Iterator<Item = i32>` captures lifetime that does not appear in bounds`.
