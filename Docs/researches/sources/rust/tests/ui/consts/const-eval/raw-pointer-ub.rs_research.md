# Research: sources/rust/tests/ui/consts/const-eval/raw-pointer-ub.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `raw pointer ub`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `const MISALIGNED_LOAD` is declared in `const MISALIGNED_LOAD: () = unsafe {`.
- `const MISALIGNED_STORE` is declared in `const MISALIGNED_STORE: () = unsafe {`.
- `const MISALIGNED_COPY` is declared in `const MISALIGNED_COPY: () = unsafe {`.
- `const MISALIGNED_FIELD` is declared in `const MISALIGNED_FIELD: () = unsafe {`.
- `struct Aligned` is declared in `struct Aligned(f32);`.
- `const OOB` is declared in `const OOB: () = unsafe {`.
- `fn main` is declared in `fn main() {}`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 5 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ ignore-parallel-frontend different alloc ids`; `#[repr(align(16))]`; `let _val = *ptr; //~NOTE: failed here`; `//~^ERROR: based on pointer with alignment 1, but alignment 4 is required`; `*ptr = 0; //~NOTE: failed here`; `//~^ NOTE failed inside this call`; `//~| NOTE inside `std::ptr::copy_nonoverlapping::<u32>``; `//~| ERROR accessing memory with alignment 1, but alignment 4 is required`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
