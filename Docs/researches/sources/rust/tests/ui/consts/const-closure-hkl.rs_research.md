# Research: sources/rust/tests/ui/consts/const-closure-hkl.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const closure hkl`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking. It enables unstable feature gate(s): `const_closures`, `const_trait_impl`.

## Important APIs/Data Structures
- `fn partial_compare` is declared in `const fn partial_compare() {`.
- `fn chaining_impl` is declared in `const fn chaining_impl(x: impl for<'a> [const] FnOnce(&'a usize, &'a usize)) {`.
- `fn main` is declared in `fn main() {}`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Revision-specific directives mean compiletest runs the file under multiple configurations.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`; `//@ revisions: current next`; `//@ ignore-compare-mode-next-solver (explicit revisions)`; `//@[next] compile-flags: -Znext-solver`; `#![feature(const_trait_impl)]`; `#![feature(const_closures)]`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
