# Research: sources/rust/tests/ui/suggestions/private-field.rs

## Purpose
This Rust UI fixture covers field access, privacy, and field-or-method suggestion diagnostics. It is a diagnostic test centered on `test`, `S`, `MyString`, `MyVec` and expects diagnostics such as `no field `cap` on type `S` [E0609]`, `E0609`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `test`.
- Local types, traits, aliases, or unions: `S`, `MyString`, `MyVec`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `compile-flags: --crate-type lib`. Rustc invocation integration is visible through `compile-flags: --crate-type lib`. Diagnostic matching integrates with inline `//~` annotations for `no field `cap` on type `S` [E0609]`, `E0609`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: `compile-flags: --crate-type lib`. Rustc/environment flags: `compile-flags: --crate-type lib`. Expected errors: 2 unique diagnostic tokens, including `no field `cap` on type `S` [E0609]`, `E0609`.
