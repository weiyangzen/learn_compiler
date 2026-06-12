# Research: sources/rust/tests/ui/consts/const-eval/heap/alloc_intrinsic_errors.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `alloc intrinsic errors`. It is scoped to `sources/rust/tests/ui/consts/const-eval/heap` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `const_heap`, `core_intrinsics`.

## Important APIs/Data Structures
- `const FOO` is declared in `const FOO: i32 = foo(); //~ ERROR 3 is not a power of 2`.
- `fn foo` is declared in `const fn foo() -> i32 {`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 1 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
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
- Compiletest directives/annotations observed: `//@ dont-require-annotations: NOTE`; `#![feature(core_intrinsics)]`; `#![feature(const_heap)]`; `const FOO: i32 = foo(); //~ ERROR 3 is not a power of 2`; `let _ = intrinsics::const_allocate(4, 3) as *mut i32; //~ NOTE inside `foo``.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
