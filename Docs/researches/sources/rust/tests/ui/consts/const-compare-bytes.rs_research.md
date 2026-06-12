# Research: sources/rust/tests/ui/consts/const-compare-bytes.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const compare bytes`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution. It enables unstable feature gate(s): `core_intrinsics, const_cmp`.

## Important APIs/Data Structures
- `fn main` is declared in `fn main() {`.
- `const A` is declared in `const A: i32 = unsafe {`.
- `const B` is declared in `const B: i32 = unsafe {`.
- `const C` is declared in `const C: i32 = unsafe {`.
- `const D` is declared in `const D: i32 = unsafe {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 4 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- `use std::intrinsics::compare_bytes;`
- uses macro invocation `assert!`.
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#![feature(core_intrinsics, const_cmp)]`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
