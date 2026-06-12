# Research: sources/rust/tests/ui/const-ptr/out_of_bounds_read.rs

## Purpose
This Rust UI test covers constant pointer evaluation behavior for `out of bounds read`. It is scoped to `sources/rust/tests/ui/const-ptr` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `fn main` is declared in `fn main() {`.
- `const DATA` is declared in `const DATA: [u32; 1] = [42];`.
- `const PAST_END_PTR` is declared in `const PAST_END_PTR: *const u32 = unsafe { DATA.as_ptr().add(1) };`.
- `const _READ` is declared in `const _READ: u32 = unsafe { ptr::read(PAST_END_PTR) };`.
- `const _CONST_READ` is declared in `const _CONST_READ: u32 = unsafe { PAST_END_PTR.read() };`.
- `const _MUT_READ` is declared in `const _MUT_READ: u32 = unsafe { (PAST_END_PTR as *mut u32).read() };`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 5 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- `use std::ptr;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to diagnostic wording and span placement for arithmetic or indexing failures.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ ignore-parallel-frontend different alloc ids`; `//~^ ERROR at or beyond the end of the allocation`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
