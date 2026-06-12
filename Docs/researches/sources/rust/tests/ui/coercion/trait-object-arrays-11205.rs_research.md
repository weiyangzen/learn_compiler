# Research: sources/rust/tests/ui/coercion/trait-object-arrays-11205.rs

## Purpose
This source is a focused Rust UI regression for type coercion, unsizing, reborrow, and least-upper-bound behavior. It targets trait object arrays regression for issue 11205, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `dummy`, `foo`, `foos`, `foog`, `bar`, `bars`, `main`. Types/traits: `Foo`, `T`, `F`, `M`. Impl blocks cover `Foo for isize`. Compiler-facing constructs include `dynamic trait objects`, `array/slice coercions`, `box/smart pointer coercions`, `function item or pointer coercions`.

## Control Flow
The test enters through `main`; then lets expression typing attempt coercions at argument, return, assignment, array, or LUB sites; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for type coercion, unsizing, reborrow, and least-upper-bound behavior. Compiletest directives steer the harness with `run-pass`. Coercion integration points include expected-type propagation, autoderef/autoref, unsizing, trait object normalization, and LUB computation.

## Risks
Coercion behavior is affected by expected-type propagation order and may change when inference fallback or trait object rules change.

## Test/Build Signals
The strongest signal is `run-pass`: the program must compile and execute successfully under compiletest.
