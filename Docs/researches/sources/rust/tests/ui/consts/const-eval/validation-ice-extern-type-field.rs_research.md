# Research: sources/rust/tests/ui/consts/const-eval/validation-ice-extern-type-field.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `validation ice extern type field`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `extern_types`.

## Important APIs/Data Structures
- `type Opaque` is declared in `type Opaque;`.
- `struct ThinDst` is declared in `struct ThinDst {`.
- `const C1` is declared in `const C1: &ThinDst = unsafe { std::mem::transmute(b"d".as_ptr()) };`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- contains an `extern` block for foreign item linkage.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `#![feature(extern_types)]`; `//~^ERROR: `extern type` field does not have a known offset`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
