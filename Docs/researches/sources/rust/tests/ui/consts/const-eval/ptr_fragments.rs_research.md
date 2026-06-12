# Research: sources/rust/tests/ui/consts/const-eval/ptr_fragments.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `ptr fragments`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `type Byte` is declared in `type Byte = MaybeUninit<u8>;`.
- `fn memcpy` is declared in `const unsafe fn memcpy(dst: *mut Byte, src: *const Byte, n: usize) {`.
- `const _MEMCPY` is declared in `const _MEMCPY: () = unsafe {`.
- `const _MEMCPY_OFFSET` is declared in `const _MEMCPY_OFFSET: () = unsafe {`.
- `const MEMCPY_RET` is declared in `const MEMCPY_RET: MaybeUninit<*const i32> = unsafe {`.
- `fn reassemble_ptr_fragments_in_static` is declared in `fn reassemble_ptr_fragments_in_static() {`.
- `static DATA` is declared in `static DATA: i32 = 1i32;`.
- `struct Thing` is declared in `struct Thing {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 5 named const item(s).
- defines 2 static item(s).
- runtime assertions in `main` validate the successfully compiled value path.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- `use std::mem::{self, MaybeUninit, transmute};`
- `use std::ptr;`
- uses macro invocation `assert!`.
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#[allow(dead_code)]`; `#[cfg(target_pointer_width = "64")]`; `#[cfg(target_pointer_width = "32")]`; `#[cfg(not(target_arch = "s390x"))]`; `#[repr(C)]`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
