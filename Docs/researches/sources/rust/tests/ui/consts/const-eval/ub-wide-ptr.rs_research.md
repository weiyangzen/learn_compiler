# Research: sources/rust/tests/ui/consts/const-eval/ub-wide-ptr.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `ub wide ptr`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `ptr_metadata`.

## Important APIs/Data Structures
- `struct W` is declared in `struct W<T>(T);`.
- `union MaybeUninit` is declared in `union MaybeUninit<T: Copy> {`.
- `trait Trait` is declared in `trait Trait {}`.
- `impl` block exercises trait/type behavior through `impl Trait for bool {}`.
- `struct MyStr` is declared in `struct MyStr(str);`.
- `struct MySlice` is declared in `struct MySlice<T: ?Sized>(bool, T);`.
- `type MySliceBool` is declared in `type MySliceBool = MySlice<[bool]>;`.
- `const STR_VALID` is declared in `const STR_VALID: &str = unsafe { mem::transmute((&42u8, 1usize)) };`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 35 named const item(s).
- defines 2 static item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- `use std::{ptr, mem};`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Sensitive to diagnostic wording and span placement for arithmetic or indexing failures.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `#![allow(unused, unnecessary_transmutes)]`; `#![feature(ptr_metadata)]`; `//@ ignore-parallel-frontend different alloc ids`; `//@ normalize-stderr: "(the raw bytes of the constant) \(size: [0-9]*, align: [0-9]*\)" -> "$1 (size: $$SIZE, align: $$ALIGN)"`; `//@ normalize-stderr: "([0-9a-f][0-9a-f] |__ |╾─*ALLOC[0-9]+(\+[a-z0-9]+)?(<imm>)?─*╼ )+ *│.*" -> "HEX_DUMP"`; `//@ normalize-stderr: "offset \d+" -> "offset N"`; `//@ normalize-stderr: "size \d+" -> "size N"`; `//@ normalize-stderr: "0x[0-9](\.\.|\])" -> "0x%$1"`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
