# Research: sources/rust/tests/ui/consts/const-eval/transmute-size-mismatch.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `transmute size mismatch`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `core_intrinsics`, `custom_mir`.

## Important APIs/Data Structures
- `fn mir_transmute` is declared in `const unsafe fn mir_transmute<T, U>(x: T) -> U {`.
- `const FROM_BIGGER` is declared in `const FROM_BIGGER: u16 = unsafe { mir_transmute(123_i32) }; //~ NOTE failed inside this call`.
- `const FROM_SMALLER` is declared in `const FROM_SMALLER: u32 = unsafe { mir_transmute(123_i16) }; //~ NOTE failed inside this call`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 2 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- `use std::intrinsics::mir::*;`
- uses macro invocation `mir!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `#![feature(core_intrinsics)]`; `#![feature(custom_mir)]`; `#[custom_mir(dialect = "runtime", phase = "initial")]`; `//~^ NOTE inside `mir_transmute`; `//~| NOTE inside `mir_transmute`; `//~| NOTE the failure occurred here`; `const FROM_BIGGER: u16 = unsafe { mir_transmute(123_i32) }; //~ NOTE failed inside this call`; `//~^ ERROR transmuting from 4-byte type to 2-byte type: `i32` -> `u16``.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
