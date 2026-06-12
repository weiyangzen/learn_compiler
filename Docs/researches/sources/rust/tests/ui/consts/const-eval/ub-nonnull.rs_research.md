# Research: sources/rust/tests/ui/consts/const-eval/ub-nonnull.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `ub nonnull`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `rustc_attrs, ptr_metadata`.

## Important APIs/Data Structures
- `const NON_NULL` is declared in `const NON_NULL: NonNull<u8> = unsafe { mem::transmute(1usize) };`.
- `const NON_NULL_PTR` is declared in `const NON_NULL_PTR: NonNull<u8> = unsafe { mem::transmute(&1) };`.
- `const NULL_PTR` is declared in `const NULL_PTR: NonNull<u8> = unsafe { mem::transmute(0usize) };`.
- `const OUT_OF_BOUNDS_PTR` is declared in `const OUT_OF_BOUNDS_PTR: NonNull<u8> = { unsafe {`.
- `const NULL_U8` is declared in `const NULL_U8: NonZero<u8> = unsafe { mem::transmute(0u8) };`.
- `const NULL_USIZE` is declared in `const NULL_USIZE: NonZero<usize> = unsafe { mem::transmute(0usize) };`.
- `union MaybeUninit` is declared in `union MaybeUninit<T: Copy> {`.
- `const UNINIT` is declared in `const UNINIT: NonZero<u8> = unsafe { MaybeUninit { uninit: () }.init };`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 9 named const item(s).
- defines 1 static item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- `use std::mem;`
- `use std::ptr::NonNull;`
- `use std::num::NonZero;`
- uses macro invocation `null!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Sensitive to diagnostic wording and span placement for arithmetic or indexing failures.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ normalize-stderr: "(the raw bytes of the constant) \(size: [0-9]*, align: [0-9]*\)" -> "$1 (size: $$SIZE, align: $$ALIGN)"`; `//@ normalize-stderr: "([0-9a-f][0-9a-f] |╾─*ALLOC[0-9]+(\+[a-z0-9]+)?─*╼ )+ *│.*" -> "HEX_DUMP"`; `//@ dont-require-annotations: NOTE`; `//@ ignore-parallel-frontend different alloc ids`; `#![allow(invalid_value)]`; `#![feature(rustc_attrs, ptr_metadata)]`; `#[repr(C)]`; `//~^ ERROR invalid value`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
