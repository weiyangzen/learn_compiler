# Research: sources/rust/tests/ui/consts/const-fn-stability-calls-3.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const fn stability calls 3`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking. It participates in a cross-crate UI-test setup.

## Important APIs/Data Structures
- `fn main` is declared in `fn main() {`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.

## Dependencies
- `extern crate const_fn_lib`
- `use const_fn_lib::foo;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- It declares auxiliary build dependency/dependencies: `const_fn_lib.rs`.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Cross-crate setup requires the auxiliary crate to stay in sync with the primary test.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`; `//@ aux-build:const_fn_lib.rs`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
