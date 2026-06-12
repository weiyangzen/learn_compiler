# Research: sources/rust/tests/ui/consts/const-fn-not-safe-for-const.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const fn not safe for const`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `fn random` is declared in `fn random() -> u32 {`.
- `fn sub` is declared in `const fn sub(x: &u32) -> usize {`.
- `fn sub1` is declared in `const fn sub1() -> u32 {`.
- `static Y` is declared in `static Y: u32 = 0;`.
- `fn get_Y` is declared in `const fn get_Y() -> u32 {`.
- `fn get_Y_addr` is declared in `const fn get_Y_addr() -> &'static u32 {`.
- `fn get` is declared in `const fn get() -> u32 {`.
- `fn main` is declared in `fn main() {}`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 1 static item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- `use std::mem::transmute;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.

## Test/Build Signals
- Compiletest directives/annotations observed: `random() //~ ERROR E0015`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
