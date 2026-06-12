# Research: sources/rust/tests/ui/consts/const-eval/ptr_fragments_in_final.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `ptr fragments in final`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `type Byte` is declared in `type Byte = MaybeUninit<u8>;`.
- `fn memcpy` is declared in `const unsafe fn memcpy(dst: *mut Byte, src: *const Byte, n: usize) {`.
- `const MEMCPY_RET` is declared in `const MEMCPY_RET: MaybeUninit<*const i32> = unsafe { //~ERROR: partial pointer in final value`.
- `const MIXED_PTR` is declared in `const MIXED_PTR: MaybeUninit<*const u8> = { //~ERROR: partial pointer in final value`.
- `static A` is declared in `static A: u8 = 123;`.
- `const HALF_PTR` is declared in `const HALF_PTR: usize = std::mem::size_of::<*const ()>() / 2;`.
- `fn fragment_in_padding` is declared in `fn fragment_in_padding() -> impl Copy {`.
- `struct Thing` is declared in `struct Thing {`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 5 named const item(s).
- defines 1 static item(s).
- runtime assertions in `main` validate the successfully compiled value path.
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- `use std::{mem::{self, MaybeUninit}, ptr};`
- uses macro invocation `assert!`.
- uses macro invocation `offset_of!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ ignore-s390x different alignment on s390x make the test fail`; `#[repr(C)]`; `#[derive(Clone, Copy)]`; `const MEMCPY_RET: MaybeUninit<*const i32> = unsafe { //~ERROR: partial pointer in final value`; `const MIXED_PTR: MaybeUninit<*const u8> = { //~ERROR: partial pointer in final value`; `const A: Thing = unsafe { //~ERROR: partial pointer in final value`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
