# Research: sources/rust/tests/ui/consts/const-eval/ub-uninhabit.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `ub uninhabit`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `core_intrinsics`, `never_type`.

## Important APIs/Data Structures
- `enum Bar` is declared in `enum Bar {}`.
- `union MaybeUninit` is declared in `union MaybeUninit<T: Copy> {`.
- `const BAD_BAD_BAD` is declared in `const BAD_BAD_BAD: Bar = unsafe { MaybeUninit { uninit: () }.init };`.
- `const BAD_BAD_REF` is declared in `const BAD_BAD_REF: &Bar = unsafe { mem::transmute(1usize) };`.
- `const BAD_BAD_ARRAY` is declared in `const BAD_BAD_ARRAY: [Bar; 1] = unsafe { MaybeUninit { uninit: () }.init };`.
- `const READ_NEVER` is declared in `const READ_NEVER: () = unsafe {`.
- `fn main` is declared in `fn main() {}`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 4 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- `use std::{intrinsics, mem};`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ normalize-stderr: "(the raw bytes of the constant) \(size: [0-9]*, align: [0-9]*\)" -> "$1 (size: $$SIZE, align: $$ALIGN)"`; `//@ normalize-stderr: "([0-9a-f][0-9a-f] |╾─*ALLOC[0-9]+(\+[a-z0-9]+)?(<imm>)?─*╼ )+ *│.*" -> "HEX_DUMP"`; `//@ dont-require-annotations: NOTE`; `#![feature(core_intrinsics)]`; `#![feature(never_type)]`; `#[derive(Copy, Clone)]`; `#[repr(C)]`; `//~^ ERROR constructing invalid value`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
