# Research: sources/rust/tests/ui/consts/const-eval/heap/dealloc_intrinsic_dangling.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `dealloc intrinsic dangling`. It is scoped to `sources/rust/tests/ui/consts/const-eval/heap` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `const_heap`, `core_intrinsics`.

## Important APIs/Data Structures
- `const _X` is declared in `const _X: &'static u8 = unsafe {`.
- `const _Y` is declared in `const _Y: u8 = unsafe {`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 2 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- `use std::intrinsics;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `#![feature(core_intrinsics)]`; `#![feature(const_heap)]`; `//@ ignore-parallel-frontend different alloc ids`; `//@ normalize-stderr: "(the raw bytes of the constant) \(size: [0-9]*, align: [0-9]*\)" -> "$1 (size: $$SIZE, align: $$ALIGN)"`; `//@ normalize-stderr: "([0-9a-f][0-9a-f] |╾─*A(LLOC)?[0-9]+(\+[a-z0-9]+)?(<imm>)?─*╼ )+ *│.*" -> "HEX_DUMP"`; `//@ normalize-stderr: "HEX_DUMP\s*\n\s*HEX_DUMP" -> "HEX_DUMP"`; `//~^ ERROR: dangling reference (use-after-free)`; `//~^ ERROR: has been freed, so this pointer is dangling`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
