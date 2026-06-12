# Research: sources/rust/tests/ui/const-ptr/allowed_slices.rs

## Purpose
This Rust UI test covers constant pointer evaluation behavior for `allowed slices`. It is scoped to `sources/rust/tests/ui/const-ptr` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution. It enables unstable feature gate(s): `
    slice_from_ptr_range,
    const_slice_from_ptr_range,
`.

## Important APIs/Data Structures
- `static S0` is declared in `pub static S0: &[u32] = unsafe { from_raw_parts(dangling(), 0) };`.
- `static S1` is declared in `pub static S1: &[()] = unsafe { from_raw_parts(dangling(), 3) };`.
- `static S2` is declared in `pub static S2: &[u32] = unsafe { from_raw_parts(&D0, 1) };`.
- `static S3` is declared in `pub static S3: &[MaybeUninit<&u32>] = unsafe { from_raw_parts(&D1, 1) };`.
- `static S4` is declared in `pub static S4: &[u8] = unsafe { from_raw_parts((&D0) as *const _ as _, 3) };`.
- `static S5` is declared in `pub static S5: &[MaybeUninit<u8>] = unsafe { from_raw_parts((&D1) as *const _ as _, 2) };`.
- `static S6` is declared in `pub static S6: &[bool] = unsafe { from_raw_parts((&D0) as *const _ as _, 4) };`.
- `static S7` is declared in `pub static S7: &[u16] = unsafe {`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 3 named const item(s).
- defines 19 static item(s).
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- match expressions test pattern, discriminant, or value selection behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- `use std::{ mem::MaybeUninit, ptr, slice::{from_ptr_range, from_raw_parts}, };`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#[repr(C)]`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
