# Research: sources/rust/tests/ui/consts/const-int-unchecked.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const int unchecked`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `core_intrinsics`.

## Important APIs/Data Structures
- `const SHL_U8` is declared in `const SHL_U8: u8 = unsafe { intrinsics::unchecked_shl(5_u8, 8) };`.
- `const SHL_U16` is declared in `const SHL_U16: u16 = unsafe { intrinsics::unchecked_shl(5_u16, 16) };`.
- `const SHL_U32` is declared in `const SHL_U32: u32 = unsafe { intrinsics::unchecked_shl(5_u32, 32) };`.
- `const SHL_U64` is declared in `const SHL_U64: u64 = unsafe { intrinsics::unchecked_shl(5_u64, 64) };`.
- `const SHL_U128` is declared in `const SHL_U128: u128 = unsafe { intrinsics::unchecked_shl(5_u128, 128) };`.
- `const SHL_I8` is declared in `const SHL_I8: i8 = unsafe { intrinsics::unchecked_shl(5_i8, 8) };`.
- `const SHL_I16` is declared in `const SHL_I16: i16 = unsafe { intrinsics::unchecked_shl(5_i16, 16) };`.
- `const SHL_I32` is declared in `const SHL_I32: i32 = unsafe { intrinsics::unchecked_shl(5_i32, 32) };`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 49 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- `use std::intrinsics;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Sensitive to diagnostic wording and span placement for arithmetic or indexing failures.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `#![feature(core_intrinsics)]`; `//~^ ERROR overflowing shift`; `//~^ ERROR arithmetic overflow`; `//~^ ERROR dividing by zero`; `//~^ ERROR overflow in signed division (dividing MIN by -1)`; `//~^ ERROR calculating the remainder with a divisor of zero`; `//~^ ERROR overflow in signed remainder (dividing MIN by -1)`; `//~^ ERROR `ctlz_nonzero` called on 0`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
