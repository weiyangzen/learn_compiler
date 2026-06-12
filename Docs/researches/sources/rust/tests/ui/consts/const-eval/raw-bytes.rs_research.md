# Research: sources/rust/tests/ui/consts/const-eval/raw-bytes.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `raw bytes`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `never_type, rustc_attrs, ptr_metadata, slice_from_ptr_range, const_slice_from_ptr_range`, `pattern_types, pattern_type_macro`.

## Important APIs/Data Structures
- `enum Enum` is declared in `enum Enum {`.
- `const BAD_ENUM` is declared in `const BAD_ENUM: Enum = unsafe { mem::transmute(1usize) };`.
- `enum Enum2` is declared in `enum Enum2 {`.
- `const BAD_ENUM2` is declared in `const BAD_ENUM2: Enum2 = unsafe { mem::transmute(0usize) };`.
- `enum Never` is declared in `enum Never {}`.
- `enum UninhDiscriminant` is declared in `enum UninhDiscriminant {`.
- `const BAD_UNINHABITED_VARIANT1` is declared in `const BAD_UNINHABITED_VARIANT1: UninhDiscriminant = unsafe { mem::transmute(1u8) };`.
- `const BAD_UNINHABITED_VARIANT2` is declared in `const BAD_UNINHABITED_VARIANT2: UninhDiscriminant = unsafe { mem::transmute(3u8) };`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 47 named const item(s).
- defines 7 static item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- `use std::mem;`
- `use std::alloc::Layout;`
- `use std::ptr::NonNull;`
- `use std::num::NonZero;`
- `use std::slice::{from_ptr_range, from_raw_parts};`
- uses macro invocation `pattern_type!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Sensitive to diagnostic wording and span placement for arithmetic or indexing failures.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ stderr-per-bitwidth`; `//@ ignore-endian-big`; `//@ normalize-stderr: "╾─*ALLOC[0-9]+(\+[a-z0-9]+)?(<imm>)?─*╼" -> "╾ALLOC_ID$1╼"`; `//@ dont-require-annotations: NOTE`; `//@ ignore-parallel-frontend different alloc ids`; `#![allow(invalid_value, unnecessary_transmutes)]`; `#![feature(never_type, rustc_attrs, ptr_metadata, slice_from_ptr_range, const_slice_from_ptr_range)]`; `#![feature(pattern_types, pattern_type_macro)]`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
