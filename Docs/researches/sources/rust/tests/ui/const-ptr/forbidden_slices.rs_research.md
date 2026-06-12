# Research: sources/rust/tests/ui/const-ptr/forbidden_slices.rs

## Purpose
This Rust UI test covers constant pointer evaluation behavior for `forbidden slices`. It is scoped to `sources/rust/tests/ui/const-ptr` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `
    slice_from_ptr_range,
    const_slice_from_ptr_range,
`.

## Important APIs/Data Structures
- `static S0` is declared in `pub static S0: &[u32] = unsafe { from_raw_parts(ptr::null(), 0) };`.
- `static S1` is declared in `pub static S1: &[()] = unsafe { from_raw_parts(ptr::null(), 0) };`.
- `static S2` is declared in `pub static S2: &[u32] = unsafe { from_raw_parts(&D0, 2) };`.
- `static S4` is declared in `pub static S4: &[u8] = unsafe { from_raw_parts((&D1) as *const _ as _, 1) }; //~ ERROR: uninitialized memory`.
- `static S5` is declared in `pub static S5: &[u8] = unsafe { from_raw_parts((&D3) as *const _ as _, size_of::<&u32>()) }; //~ ERROR: pointer, but expected an integer`.
- `static S6` is declared in `pub static S6: &[bool] = unsafe { from_raw_parts((&D0) as *const _ as _, 4) }; //~ ERROR: 0x11, but expected a boolean`.
- `static S7` is declared in `pub static S7: &[u16] = unsafe {`.
- `static S8` is declared in `pub static S8: &[u64] = unsafe {`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 5 named const item(s).
- defines 18 static item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- `use std::{ mem::{size_of, MaybeUninit}, ptr, slice::{from_ptr_range, from_raw_parts}, };`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Sensitive to diagnostic wording and span placement for arithmetic or indexing failures.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ normalize-stderr: "(the raw bytes of the constant) \(size: [0-9]*, align: [0-9]*\)" -> "$1 (size: $$SIZE, align: $$ALIGN)"`; `//@ normalize-stderr: "([0-9a-f][0-9a-f] |╾─*A(LLOC)?[0-9]+(\+[a-z0-9]+)?(<imm>)?─*╼ )+ *│.*" -> "HEX_DUMP"`; `//@ ignore-parallel-frontend different alloc ids`; `#[repr(C)]`; `//~^ ERROR: null reference`; `//~^ ERROR: dangling reference (going beyond the bounds of its allocation)`; `pub static S4: &[u8] = unsafe { from_raw_parts((&D1) as *const _ as _, 1) }; //~ ERROR: uninitialized memory`; `pub static S5: &[u8] = unsafe { from_raw_parts((&D3) as *const _ as _, size_of::<&u32>()) }; //~ ERROR: pointer, but expected an integer`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
