# Research: sources/rust/tests/ui/coercion/coerce-trait-object-removes-send-bound.rs

## Purpose
This source is a focused Rust UI regression for type coercion, unsizing, reborrow, and least-upper-bound behavior. It targets coerce trait object removes send bound, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `get`, `unsize_fat_ptr`, `unsize_nested_fat_ptr`, `main`. Types/traits: `Foo`, `Bar`. Compiler-facing constructs include `unsizing coercions`, `dynamic trait objects`, `box/smart pointer coercions`, `function item or pointer coercions`. Enabled unstable features: `rustc_attrs`.

## Control Flow
The test enters through `main`; then lets expression typing attempt coercions at argument, return, assignment, array, or LUB sites; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
Imports: `std::sync::Arc`. Feature gates: `rustc_attrs`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for type coercion, unsizing, reborrow, and least-upper-bound behavior. Compiletest directives steer the harness with `run-pass`. Coercion integration points include expected-type propagation, autoderef/autoref, unsizing, trait object normalization, and LUB computation.

## Risks
The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Coercion behavior is affected by expected-type propagation order and may change when inference fallback or trait object rules change.

## Test/Build Signals
The strongest signal is `run-pass`: the program must compile and execute successfully under compiletest.
