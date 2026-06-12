# Research: sources/rust/tests/ui/coercion/coerce-unsize-subtype.rs

## Purpose
This source is a focused Rust UI regression for type coercion, unsizing, reborrow, and least-upper-bound behavior. It targets coerce unsize subtype, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `lub_short`, `long_and_short`, `long_to_short`, `long_to_short_rc`, `long_and_short_lub1`, `long_and_short_lub2`, `main`. Constants/statics: `T`. Compiler-facing constructs include `unsizing coercions`, `array/slice coercions`, `function item or pointer coercions`, `least-upper-bound coercions`.

## Control Flow
The test enters through `main`; then lets expression typing attempt coercions at argument, return, assignment, array, or LUB sites; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
Imports: `std::rc::Rc`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for type coercion, unsizing, reborrow, and least-upper-bound behavior. Compiletest directives steer the harness with `run-pass`. Coercion integration points include expected-type propagation, autoderef/autoref, unsizing, trait object normalization, and LUB computation.

## Risks
Coercion behavior is affected by expected-type propagation order and may change when inference fallback or trait object rules change.

## Test/Build Signals
The strongest signal is `run-pass`: the program must compile and execute successfully under compiletest.
