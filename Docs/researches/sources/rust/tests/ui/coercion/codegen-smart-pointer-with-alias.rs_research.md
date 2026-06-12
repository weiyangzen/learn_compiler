# Research: sources/rust/tests/ui/coercion/codegen-smart-pointer-with-alias.rs

## Purpose
This source is a focused Rust UI regression for type coercion, unsizing, reborrow, and least-upper-bound behavior. It targets codegen smart pointer with alias, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Types/traits: `Mirror`, `Any`, `Signal`, `Assoc`. Impl blocks cover `Mirror for T`, `Any for T`, `CoerceUnsized<Signal<'a, dyn Any>> for Signal<'a, i32>`. Compiler-facing constructs include `unsizing coercions`, `dynamic trait objects`, `function item or pointer coercions`. Enabled unstable features: `coerce_unsized`.

## Control Flow
The test enters through `main`; then lets expression typing attempt coercions at argument, return, assignment, array, or LUB sites; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
Imports: `std::ops::CoerceUnsized`. Feature gates: `coerce_unsized`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for type coercion, unsizing, reborrow, and least-upper-bound behavior. Compiletest directives steer the harness with `build-pass`. Coercion integration points include expected-type propagation, autoderef/autoref, unsizing, trait object normalization, and LUB computation.

## Risks
The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Coercion behavior is affected by expected-type propagation order and may change when inference fallback or trait object rules change.

## Test/Build Signals
`build-pass` indicates successful compilation/codegen is required, not just type checking.
