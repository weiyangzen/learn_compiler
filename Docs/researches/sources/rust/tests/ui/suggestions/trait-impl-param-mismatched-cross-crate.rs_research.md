# Research: sources/rust/tests/ui/suggestions/trait-impl-param-mismatched-cross-crate.rs

## Purpose
This Rust UI fixture covers compiler diagnostic suggestion behavior. It is a diagnostic test centered on `foo`, `no_params`, `has_self`, `has_two_self`, `MyStruct1`, `MyStruct2` and expects diagnostics such as `method `foo` has 0 parameters but the declaration in trait `foo` has 2`, `method `foo` has 1 parameter but the declaration in trait `foo` has 2`, `method `no_params` has 1 parameter but the declaration in trait `no_params` has 0`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `foo`, `no_params`, `has_self`, `has_two_self`, `pattern_types_in_arguments`, `main`.
- Local types, traits, aliases, or unions: `MyStruct1`, `MyStruct2`, `MyStruct3`, `MyStruct4`, `MyStruct5`, `MyStruct6`, `AliasOfI32`, `AliasOfU32`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Foo for MyStruct1`, `Foo for MyStruct2`, `Foo for MyStruct3`, `Bar for MyStruct4`, `NonIdentArguments for MyStruct5`, `Baz<()> for MyStruct6`.

## Control Flow
The fixture intentionally constructs invalid syntax, type mismatches, missing bounds, missing imports, or incorrect calls so parser, name resolution, type checking, and trait solving can produce targeted suggestions.

## Dependencies
- Direct imports or extern crates: `trait_impl_params::{Bar, Baz, Foo, NonIdentArguments}`, `trait_impl_params`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; auxiliary crates: trait-impl-params.rs; rustc parser, type checker, trait solver, and diagnostics suggestion machinery.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `run-rustfix`, `aux-build:trait-impl-params.rs`, `edition:2018`. Auxiliary build integration depends on `trait-impl-params.rs`. Diagnostic matching integrates with inline `//~` annotations for `method `foo` has 0 parameters but the declaration in trait `foo` has 2`, `method `foo` has 1 parameter but the declaration in trait `foo` has 2`, `method `no_params` has 1 parameter but the declaration in trait `no_params` has 0`, `method `has_self` has 2 parameters but the declaration in trait `has_self` has 1`, `method `has_two_self` has 1 parameter but the declaration in trait `has_two_self` has 2`, `method `pattern_types_in_arguments` has 0 parameters but the declaration in trait`, plus 2 more.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; auxiliary crate changes can alter the visible cross-crate behavior under test; suggestion tests are span-sensitive and can regress when parser recovery, method probing, trait solving, or type inference changes.

## Test/Build Signals
Compiletest directives: `run-rustfix`, `aux-build:trait-impl-params.rs`, `edition:2018`. Expected errors: 8 unique diagnostic tokens, including `method `foo` has 0 parameters but the declaration in trait `foo` has 2`, `method `foo` has 1 parameter but the declaration in trait `foo` has 2`, `method `no_params` has 1 parameter but the declaration in trait `no_params` has 0`, `method `has_self` has 2 parameters but the declaration in trait `has_self` has 1`, `method `has_two_self` has 1 parameter but the declaration in trait `has_two_self` has 2`, `method `pattern_types_in_arguments` has 0 parameters but the declaration in trait`, plus 2 more.
