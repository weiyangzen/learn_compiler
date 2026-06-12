# Research: sources/rust/tests/ui/coercion/lub_coercion_handles_safety.rs

## Purpose
This source is a focused Rust UI regression for type coercion, unsizing, reborrow, and least-upper-bound behavior. It targets lub coercion handles safety, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `safety_lub`, `lhs`, `rhs`, `target_feature_aware_safety_lub`, `rhs_unsafe`, `is_fnptr`, `is_unsafe_fnptr`, `main`. Types/traits: `FnPtr`, `UnsafeFnPtr`. Impl blocks cover `FnPtr for fn()`, `UnsafeFnPtr for unsafe fn()`. Macros: `lub`. Compiler-facing constructs include `function item or pointer coercions`, `least-upper-bound coercions`.

## Control Flow
The test enters through `main`; then lets expression typing attempt coercions at argument, return, assignment, array, or LUB sites; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
Unsafe-sensitive code appears 7 time(s).

## Integration Points
This file integrates with Rust compiletest as a UI fixture for type coercion, unsizing, reborrow, and least-upper-bound behavior. Compiletest directives steer the harness with `check-pass`, `only-x86_64`. Coercion integration points include expected-type propagation, autoderef/autoref, unsizing, trait object normalization, and LUB computation.

## Risks
Coercion behavior is affected by expected-type propagation order and may change when inference fallback or trait object rules change.

## Test/Build Signals
`check-pass` indicates the file should type-check without diagnostics.
