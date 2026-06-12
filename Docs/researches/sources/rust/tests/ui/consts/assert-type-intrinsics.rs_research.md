# Research: sources/rust/tests/ui/consts/assert-type-intrinsics.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `assert type intrinsics`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `core_intrinsics`, `never_type`.

## Important APIs/Data Structures
- `fn main` is declared in `fn main() {`.
- `const _BAD1` is declared in `const _BAD1: () = unsafe {`.
- `const _BAD2` is declared in `const _BAD2: () = {`.
- `const _BAD3` is declared in `const _BAD3: () = {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 3 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- `use std::intrinsics;`
- `use std::mem::MaybeUninit;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `#![feature(never_type)]`; `#![feature(core_intrinsics)]`; `#[allow(invalid_value)]`; `//~^ERROR: uninhabited`; `//~^ERROR: uninitialized`; `//~^ERROR: zero-initialize type `&i32``.
- Inline diagnostic annotations are part of the pass/fail signal.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
