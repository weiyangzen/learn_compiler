# Research: sources/rust/tests/ui/consts/const-eval/simd/simd-packed-non-pow2.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `simd packed non pow2`. It is scoped to `sources/rust/tests/ui/consts/const-eval/simd` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking. It enables unstable feature gate(s): `portable_simd, core_intrinsics`.

## Important APIs/Data Structures
- `const _` is declared in `const _: () = {`.
- `fn main` is declared in `fn main() {}`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 named const item(s).
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- `use std::intrinsics::simd::SimdAlign;`
- `use std::{ptr::null, simd::prelude::*};`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`; `#![feature(portable_simd, core_intrinsics)]`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
