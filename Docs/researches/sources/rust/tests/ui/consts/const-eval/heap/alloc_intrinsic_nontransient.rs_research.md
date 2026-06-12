# Research: sources/rust/tests/ui/consts/const-eval/heap/alloc_intrinsic_nontransient.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `alloc intrinsic nontransient`. It is scoped to `sources/rust/tests/ui/consts/const-eval/heap` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution. It enables unstable feature gate(s): `const_heap`, `core_intrinsics`.

## Important APIs/Data Structures
- `const FOO` is declared in `const FOO: &i32 = foo();`.
- `const FOO_RAW` is declared in `const FOO_RAW: *const i32 = foo();`.
- `fn foo` is declared in `const fn foo() -> &'static i32 {`.
- `fn main` is declared in `fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 2 named const item(s).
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
