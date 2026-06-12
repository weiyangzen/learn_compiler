# Research: sources/rust/tests/ui/coercion/sub-principals.rs

## Purpose
This source is a focused Rust UI regression for type coercion, unsizing, reborrow, and least-upper-bound behavior. It targets sub principals, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `test`, `main`. Types/traits: `Foo`, `Bar`. Compiler-facing constructs include `unsizing coercions`, `dynamic trait objects`, `function item or pointer coercions`. Enabled unstable features: `unsize`.

## Control Flow
The test enters through `main`; then lets expression typing attempt coercions at argument, return, assignment, array, or LUB sites; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
Imports: `std::marker::Unsize`. Feature gates: `unsize`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for type coercion, unsizing, reborrow, and least-upper-bound behavior. Compiletest directives steer the harness with `check-pass`, `revisions: current next`, `ignore-compare-mode-next-solver (explicit revisions)`, `[next] compile-flags: -Znext-solver`. Coercion integration points include expected-type propagation, autoderef/autoref, unsizing, trait object normalization, and LUB computation.

## Risks
The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Coercion behavior is affected by expected-type propagation order and may change when inference fallback or trait object rules change.

## Test/Build Signals
`check-pass` indicates the file should type-check without diagnostics. Compile flags from directives are `[next] compile-flags: -Znext-solver`.
