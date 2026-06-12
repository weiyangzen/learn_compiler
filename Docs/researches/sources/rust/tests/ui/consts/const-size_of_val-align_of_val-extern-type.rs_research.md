# Research: sources/rust/tests/ui/consts/const-size_of_val-align_of_val-extern-type.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const size of val align of val extern type`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `core_intrinsics`, `extern_types`.

## Important APIs/Data Structures
- `type Opaque` is declared in `type Opaque;`.
- `const _SIZE` is declared in `const _SIZE: usize = unsafe { size_of_val(&4 as *const i32 as *const Opaque) };`.
- `const _ALIGN` is declared in `const _ALIGN: usize = unsafe { align_of_val(&4 as *const i32 as *const Opaque) };`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 2 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- `use std::intrinsics::{align_of_val, size_of_val};`
- contains an `extern` block for foreign item linkage.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `#![feature(extern_types)]`; `#![feature(core_intrinsics)]`; `//~^ ERROR: the size for values of type `Opaque` cannot be known`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
