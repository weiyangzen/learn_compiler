# Research: sources/rust/tests/ui/const-generics/associated-const-bindings/dyn-compat-non-type-assoc-const.rs

## Purpose
This Rust UI test covers associated const equality bindings, projection, and dyn-compatibility. It is a diagnostic regression fixture centered on `main`, `Trait` and expects diagnostics such as `the trait `Trait` is not dyn compatible`, `use of trait associated const not defined as `type const``.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `Trait`.
- Constants and statics: `K`.
- Macro definitions: No named items in this category.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; expected diagnostic annotations in `//~` comments; nightly feature gates: min_generic_const_args; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `dont-require-annotations: NOTE`. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `the trait `Trait` is not dyn compatible`, `use of trait associated const not defined as `type const``.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: `dont-require-annotations: NOTE`. Feature gates: `min_generic_const_args`. Expected errors: 2 unique diagnostic tokens, including `the trait `Trait` is not dyn compatible`, `use of trait associated const not defined as `type const``.
