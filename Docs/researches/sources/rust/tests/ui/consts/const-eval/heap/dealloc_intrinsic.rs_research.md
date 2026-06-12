# Research: sources/rust/tests/ui/consts/const-eval/heap/dealloc_intrinsic.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `dealloc intrinsic`. It is scoped to `sources/rust/tests/ui/consts/const-eval/heap` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution. It enables unstable feature gate(s): `const_heap`, `core_intrinsics`.

## Important APIs/Data Structures
- `const _X` is declared in `const _X: () = unsafe {`.
- `const Y` is declared in `const Y: &u32 = unsafe {`.
- `const Z` is declared in `const Z: &u32 = &42;`.
- `const _Z` is declared in `const _Z: () = unsafe {`.
- `fn main` is declared in `fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 4 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- `use std::intrinsics;`
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#![feature(core_intrinsics)]`; `#![feature(const_heap)]`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
