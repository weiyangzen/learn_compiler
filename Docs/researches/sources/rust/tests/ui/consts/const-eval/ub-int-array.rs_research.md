# Research: sources/rust/tests/ui/consts/const-eval/ub-int-array.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `ub int array`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `union MaybeUninit` is declared in `union MaybeUninit<T: Copy> {`.
- `impl` block exercises trait/type behavior through `impl<T: Copy> MaybeUninit<T> {`.
- `fn new` is declared in `const fn new(t: T) -> Self {`.
- `const UNINIT_INT_0` is declared in `const UNINIT_INT_0: [u32; 3] = unsafe {`.
- `const UNINIT_INT_1` is declared in `const UNINIT_INT_1: [u32; 3] = unsafe {`.
- `const UNINIT_INT_2` is declared in `const UNINIT_INT_2: [u32; 3] = unsafe {`.
- `fn main` is declared in `fn main() {}`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 3 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- `use std::mem;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ dont-require-annotations: NOTE`; `#[repr(C)]`; `//~^ ERROR invalid value of type [u32; 3]: at [0]`; `//~^ ERROR invalid value of type [u32; 3]: at [1]`; `//~^ ERROR invalid value of type [u32; 3]: at [2]`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
