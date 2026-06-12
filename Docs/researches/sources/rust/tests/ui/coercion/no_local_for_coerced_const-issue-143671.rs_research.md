# Research: sources/rust/tests/ui/coercion/no_local_for_coerced_const-issue-143671.rs

## Purpose
This source is a focused Rust UI regression for type coercion, unsizing, reborrow, and least-upper-bound behavior. It targets no local for coerced const issue regression for issue 143671, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `drop`, `main`, `coercion_on_weak_in_const`, `coercion_on_weak_as_cast`. Types/traits: `X`. Constants/statics: `Y`, `X`. Impl blocks cover `Drop for X<'a, T>`. Compiler-facing constructs include `unsizing coercions`, `dynamic trait objects`, `mutability-sensitive coercions`, `function item or pointer coercions`. Enabled unstable features: `unsize`, `coerce_unsized`.

## Control Flow
The test enters through `main`; then lets expression typing attempt coercions at argument, return, assignment, array, or LUB sites; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
Imports: `std::fmt::Display`, `std::marker::Unsize`, `std::ops::CoerceUnsized`, `std::rc::Weak`. Feature gates: `unsize`, `coerce_unsized`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for type coercion, unsizing, reborrow, and least-upper-bound behavior. Compiletest directives steer the harness with `run-pass`. Coercion integration points include expected-type propagation, autoderef/autoref, unsizing, trait object normalization, and LUB computation.

## Risks
The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Coercion behavior is affected by expected-type propagation order and may change when inference fallback or trait object rules change.

## Test/Build Signals
The strongest signal is `run-pass`: the program must compile and execute successfully under compiletest.
