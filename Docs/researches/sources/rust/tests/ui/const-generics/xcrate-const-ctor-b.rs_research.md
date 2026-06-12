# Research: sources/rust/tests/ui/const-generics/xcrate-const-ctor-b.rs

## Purpose
This Rust UI test covers const generics behavior for `xcrate const ctor b`. It is scoped to `sources/rust/tests/ui/const-generics` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking. It enables unstable feature gate(s): `adt_const_params`. It participates in a cross-crate UI-test setup.

## Important APIs/Data Structures
- `fn bar` is declared in `fn bar<const N: Foo>() {}`.
- `fn baz` is declared in `fn baz() {`.
- `fn main` is declared in `fn main() {}`.

## Control Flow
- contains `fn main` as the compiletest entry point.

## Dependencies
- `extern crate xcrate_const_ctor_a`
- `use xcrate_const_ctor_a::Foo;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- It declares auxiliary build dependency/dependencies: `xcrate-const-ctor-a.rs`.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.
- Cross-crate setup requires the auxiliary crate to stay in sync with the primary test.
- Const-generic inference, normalization, and parameter ordering changes can alter type-check results.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`; `//@ aux-build:xcrate-const-ctor-a.rs`; `#![feature(adt_const_params)]`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
