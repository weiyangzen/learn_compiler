# Research: sources/rust/tests/ui/consts/const-eval/ub-enum.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `ub enum`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `never_type`.

## Important APIs/Data Structures
- `struct Wrap` is declared in `struct Wrap<T>(T);`.
- `enum Never` is declared in `enum Never {}`.
- `enum Enum` is declared in `enum Enum {`.
- `const GOOD_ENUM` is declared in `const GOOD_ENUM: Enum = unsafe { mem::transmute(0usize) };`.
- `const BAD_ENUM` is declared in `const BAD_ENUM: Enum = unsafe { mem::transmute(1usize) };`.
- `const BAD_ENUM_PTR` is declared in `const BAD_ENUM_PTR: Enum = unsafe { mem::transmute(&1) };`.
- `const BAD_ENUM_WRAPPED` is declared in `const BAD_ENUM_WRAPPED: Wrap<Enum> = unsafe { mem::transmute(&1) };`.
- `enum Enum2` is declared in `enum Enum2 {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 18 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- match expressions test pattern, discriminant, or value selection behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- `use std::mem;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ normalize-stderr: "(the raw bytes of the constant) \(size: [0-9]*, align: [0-9]*\)" -> "$1 (size: $$SIZE, align: $$ALIGN)"`; `//@ normalize-stderr: "([0-9a-f][0-9a-f] |__ |╾─*ALLOC[0-9]+(\+[a-z0-9]+)?(<imm>)?─*╼ )+ *│.*" -> "HEX_DUMP"`; `//@ normalize-stderr: "0x0+" -> "0x0"`; `//@ normalize-stderr: "0x[0-9](\.\.|\])" -> "0x%$1"`; `//@ dont-require-annotations: NOTE`; `//@ ignore-parallel-frontend different alloc ids`; `#![feature(never_type)]`; `#![allow(invalid_value, unnecessary_transmutes)]`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
