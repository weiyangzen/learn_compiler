# Research: sources/rust/tests/ui/consts/const-eval/heap/alloc_intrinsic_zero_sized.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `alloc intrinsic zero sized`. It is scoped to `sources/rust/tests/ui/consts/const-eval/heap` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution. It enables unstable feature gate(s): `const_heap`, `core_intrinsics`.

## Important APIs/Data Structures
- `struct ZST` is declared in `struct ZST;`.
- `fn main` is declared in `fn main() {`.
- `const` item is declared in `const {`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- `use std::intrinsics;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#![feature(core_intrinsics)]`; `#![feature(const_heap)]`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
