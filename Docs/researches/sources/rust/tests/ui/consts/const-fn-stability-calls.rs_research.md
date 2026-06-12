# Research: sources/rust/tests/ui/consts/const-fn-stability-calls.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const fn stability calls`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution. It participates in a cross-crate UI-test setup.

## Important APIs/Data Structures
- `static FOO` is declared in `static FOO: usize = foo();`.
- `const BAR` is declared in `const BAR: usize = foo();`.
- `const $n` is declared in `const $n: $t = $v;`.
- `fn main` is declared in `fn main() {`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 1 named const item(s).
- defines 1 static item(s).

## Dependencies
- `extern crate const_fn_lib`
- `use const_fn_lib::foo;`
- uses macro invocation `constant!`.
- uses macro invocation `macro_rules!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- It declares auxiliary build dependency/dependencies: `const_fn_lib.rs`.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Cross-crate setup requires the auxiliary crate to stay in sync with the primary test.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#![allow(dead_code)]`; `#![allow(unused_variables)]`; `//@ aux-build:const_fn_lib.rs`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
