# Research: sources/rust/tests/ui/consts/const-eval/ub-ref-ptr.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `ub ref ptr`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `pattern_types, pattern_type_macro`.

## Important APIs/Data Structures
- `union MaybeUninit` is declared in `union MaybeUninit<T: Copy> {`.
- `const UNALIGNED` is declared in `const UNALIGNED: &u16 = unsafe { mem::transmute(&[0u8; 4]) };`.
- `const UNALIGNED_BOX` is declared in `const UNALIGNED_BOX: Box<u16> = unsafe { mem::transmute(&[0u8; 4]) };`.
- `const NULL` is declared in `const NULL: &u16 = unsafe { mem::transmute(0usize) };`.
- `const NULL_BOX` is declared in `const NULL_BOX: Box<u16> = unsafe { mem::transmute(0usize) };`.
- `const MAYBE_NULL_BOX` is declared in `const MAYBE_NULL_BOX: Box<()> = unsafe { mem::transmute({`.
- `const REF_AS_USIZE` is declared in `const REF_AS_USIZE: usize = unsafe { mem::transmute(&0) };`.
- `const REF_AS_USIZE_SLICE` is declared in `const REF_AS_USIZE_SLICE: &[usize] = &[unsafe { mem::transmute(&0) }];`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 18 named const item(s).
- defines 1 static item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- `use std::{mem, pat::pattern_type};`
- uses macro invocation `pattern_type!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ normalize-stderr: "(the raw bytes of the constant) \(size: [0-9]*, align: [0-9]*\)" -> "$1 (size: $$SIZE, align: $$ALIGN)"`; `//@ normalize-stderr: "([0-9a-f][0-9a-f] |__ |╾─*ALLOC[0-9]+(\+[a-z0-9]+)?(<imm>)?─*╼ )+ *│.*" -> "HEX_DUMP"`; `//@ dont-require-annotations: NOTE`; `//@ normalize-stderr: "0x[0-9](\.\.|\])" -> "0x%$1"`; `#![feature(pattern_types, pattern_type_macro)]`; `#![allow(invalid_value)]`; `//@ ignore-parallel-frontend different alloc ids`; `#[repr(C)]`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
