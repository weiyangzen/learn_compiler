# Research: sources/rust/tests/ui/consts/const-needs_drop-monomorphic.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const needs drop monomorphic`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `generic_const_exprs`.

## Important APIs/Data Structures
- `struct Bool` is declared in `struct Bool<const B: bool> {}`.
- `impl` block exercises trait/type behavior through `impl Bool<true> {`.
- `fn assert` is declared in `fn assert() {}`.
- `fn f` is declared in `fn f<T>() {`.
- `fn main` is declared in `fn main() {`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- inline diagnostic annotations bind expected diagnostics to precise source spans.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `#![feature(generic_const_exprs)]`; `#![allow(const_evaluatable_unchecked)]`; `#![allow(incomplete_features)]`; `//~^ ERROR no associated function or constant named `assert` found`; `//~| ERROR unconstrained generic constant`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
