# Research: sources/rust/tests/ui/consts/const-closure-in-trait-impl.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const closure in trait impl`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking. It enables unstable feature gate(s): `const_closures, const_destruct, const_trait_impl`.

## Important APIs/Data Structures
- `trait T` is declared in `const trait T {`.
- `fn a` is declared in `fn a(&mut self, f: impl [const] Fn() + [const] Destruct);`.
- `fn b` is declared in `fn b(&mut self);`.
- `struct S` is declared in `struct S;`.
- `impl` block exercises trait/type behavior through `impl const T for S {`.
- `fn a` is declared in `fn a(&mut self, f: impl [const] Fn() + [const] Destruct) {`.
- `fn b` is declared in `fn b(&mut self) {`.
- `fn main` is declared in `fn main() {}`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- `use std::marker::Destruct;`
- `use std::num::NonZero;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`; `#![feature(const_closures, const_destruct, const_trait_impl)]`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
