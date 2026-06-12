# Research: sources/rust/tests/ui/suggestions/enum-method-probe.rs

## Purpose
This Rust UI fixture covers method lookup and associated-function suggestion diagnostics. It is a diagnostic test centered on `get`, `test_result_in_result`, `async_test_result_in_result`, `test_result_in_unit_return`, `Foo` and expects diagnostics such as `no method named `get` found for enum `Result<T, E>` in the current scope`, `no method named `get` found for enum `Option<T>` in the current scope`, `method `len` is private`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `get`, `test_result_in_result`, `async_test_result_in_result`, `test_result_in_unit_return`, `async_test_result_in_unit_return`, `test_option_in_option`, `test_option_in_unit_return`, `test_option_private_method`, `main`.
- Local types, traits, aliases, or unions: `Foo`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Foo`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `edition: 2021`, `run-rustfix`. Diagnostic matching integrates with inline `//~` annotations for `no method named `get` found for enum `Result<T, E>` in the current scope`, `no method named `get` found for enum `Option<T>` in the current scope`, `method `len` is private`.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: `edition: 2021`, `run-rustfix`. Expected errors: 3 unique diagnostic tokens, including `no method named `get` found for enum `Result<T, E>` in the current scope`, `no method named `get` found for enum `Option<T>` in the current scope`, `method `len` is private`.
