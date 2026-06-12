# Research: sources/rust/tests/ui/coercion/trait-object-coercion-distribution-9951.rs

## Purpose
This source is a focused Rust UI regression for type coercion, unsizing, reborrow, and least-upper-bound behavior. It targets trait object coercion distribution regression for issue 9951, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `noop`, `main`. Types/traits: `Bar`. Impl blocks cover `Bar for u8`. Compiler-facing constructs include `dynamic trait objects`, `box/smart pointer coercions`, `function item or pointer coercions`, `never type coercions`.

## Control Flow
The test enters through `main`; then lets expression typing attempt coercions at argument, return, assignment, array, or LUB sites; then expects 0 error annotation(s) and 1 warning annotation(s) to match rustc output.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for type coercion, unsizing, reborrow, and least-upper-bound behavior. Compiletest directives steer the harness with `run-pass`. Coercion integration points include expected-type propagation, autoderef/autoref, unsizing, trait object normalization, and LUB computation.

## Risks
Coercion behavior is affected by expected-type propagation order and may change when inference fallback or trait object rules change.

## Test/Build Signals
The strongest signal is `run-pass`: the program must compile and execute successfully under compiletest. Inline annotations request 0 error(s), 1 warning(s), and 0 note/help marker(s).
