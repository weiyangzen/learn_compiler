# Research: sources/rust/tests/ui/consts/const-try.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const try`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking. It enables unstable feature gate(s): `const_trait_impl`, `const_try`, `try_trait_v2`, `try_trait_v2_residual`.

## Important APIs/Data Structures
- `struct TryMe` is declared in `struct TryMe;`.
- `struct Error` is declared in `struct Error;`.
- `impl` block exercises trait/type behavior through `impl const FromResidual<Error> for TryMe {`.
- `fn from_residual` is declared in `fn from_residual(residual: Error) -> Self {`.
- `impl` block exercises trait/type behavior through `impl const Try for TryMe {`.
- `type Output` is declared in `type Output = ();`.
- `type Residual` is declared in `type Residual = Error;`.
- `fn from_output` is declared in `fn from_output(output: Self::Output) -> Self {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `const fn` definitions used by compile-time evaluation.
- defines 1 named const item(s).
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- `use std::ops::{ControlFlow, FromResidual, Residual, Try};`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Revision-specific directives mean compiletest runs the file under multiple configurations.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`; `//@ revisions: current next`; `//@[next] compile-flags: -Znext-solver`; `#![crate_type = "lib"]`; `#![feature(try_trait_v2)]`; `#![feature(try_trait_v2_residual)]`; `#![feature(const_trait_impl)]`; `#![feature(const_try)]`.
