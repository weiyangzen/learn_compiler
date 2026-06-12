# Research: sources/rust/tests/ui/consts/const-compare-bytes-ub.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const compare bytes ub`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `core_intrinsics, const_cmp`.

## Important APIs/Data Structures
- `fn main` is declared in `fn main() {`.
- `const LHS_NULL` is declared in `const LHS_NULL: i32 = unsafe {`.
- `const RHS_NULL` is declared in `const RHS_NULL: i32 = unsafe {`.
- `const DANGLING_PTR_NON_ZERO_LENGTH` is declared in `const DANGLING_PTR_NON_ZERO_LENGTH: i32 = unsafe {`.
- `const LHS_OUT_OF_BOUNDS` is declared in `const LHS_OUT_OF_BOUNDS: i32 = unsafe {`.
- `const RHS_OUT_OF_BOUNDS` is declared in `const RHS_OUT_OF_BOUNDS: i32 = unsafe {`.
- `const LHS_UNINIT` is declared in `const LHS_UNINIT: i32 = unsafe {`.
- `const RHS_UNINIT` is declared in `const RHS_UNINIT: i32 = unsafe {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 8 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- `use std::intrinsics::compare_bytes;`
- `use std::mem::MaybeUninit;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Sensitive to diagnostic wording and span placement for arithmetic or indexing failures.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-fail`; `//@ ignore-parallel-frontend different alloc ids`; `#![feature(core_intrinsics, const_cmp)]`; `//~^ ERROR memory access failed`; `//~^ ERROR memory is uninitialized`; `//~^ ERROR unable to turn pointer into integer`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
