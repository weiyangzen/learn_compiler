# Research: sources/rust/tests/ui/suggestions/missing-lifetime-specifier.rs

## Purpose
This Rust UI fixture covers impl Trait, trait-object, and lifetime suggestion diagnostics. It is a diagnostic test centered on `main`, `Foo`, `Bar`, `Qux`, `Tar` and expects diagnostics such as `missing lifetime specifiers`, `union takes 2 lifetime arguments but 1 lifetime argument`, `missing lifetime specifier`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `Foo`, `Bar`, `Qux`, `Tar`.
- Constants and statics: `a`, `b`, `c`, `d`, `e`, `f`.
- Macro definitions: No named items in this category.
- Attributes that shape the test surface: `thread_local`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: `std::cell::RefCell`, `std::collections::HashMap`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `ignore-wasm globals are used instead of thread locals`, `ignore-emscripten globals are used instead of thread locals`, `ignore-android does not use #[thread_local]`, `ignore-nto does not use #[thread_local]`, `compile-flags: -Zdeduplicate-diagnostics=yes`. Rustc invocation integration is visible through `compile-flags: -Zdeduplicate-diagnostics=yes`. Diagnostic matching integrates with inline `//~` annotations for `missing lifetime specifiers`, `union takes 2 lifetime arguments but 1 lifetime argument`, `missing lifetime specifier`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: `ignore-wasm globals are used instead of thread locals`, `ignore-emscripten globals are used instead of thread locals`, `ignore-android does not use #[thread_local]`, `ignore-nto does not use #[thread_local]`, `compile-flags: -Zdeduplicate-diagnostics=yes`. Rustc/environment flags: `compile-flags: -Zdeduplicate-diagnostics=yes`. Expected errors: 3 unique diagnostic tokens, including `missing lifetime specifiers`, `union takes 2 lifetime arguments but 1 lifetime argument`, `missing lifetime specifier`.
