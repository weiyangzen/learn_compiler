# Research: sources/rust/tests/ui/consts/const-eval/valid-const.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `valid const`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking. It enables unstable feature gate(s): `maybe_dangling`.

## Important APIs/Data Structures
- `const NON_NULL_PTR1` is declared in `const NON_NULL_PTR1: NonNull<u8> = unsafe { mem::transmute(1usize) };`.
- `const NON_NULL_PTR2` is declared in `const NON_NULL_PTR2: NonNull<u8> = unsafe { mem::transmute(&0) };`.
- `const NON_NULL_U8` is declared in `const NON_NULL_U8: NonZero<u8> = unsafe { mem::transmute(1u8) };`.
- `const NON_NULL_USIZE` is declared in `const NON_NULL_USIZE: NonZero<usize> = unsafe { mem::transmute(1usize) };`.
- `const UNIT` is declared in `const UNIT: () = ();`.
- `const INVALID_INSIDE_MAYBE_DANGLING` is declared in `const INVALID_INSIDE_MAYBE_DANGLING: MaybeDangling<&bool> = unsafe { std::mem::transmute(&5u8) };`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 6 named const item(s).
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- `use std::mem;`
- `use std::ptr::NonNull;`
- `use std::num::NonZero;`
- `use std::mem::MaybeDangling;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`; `#![feature(maybe_dangling)]`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
