# Research: sources/rust/tests/ui/consts/const-mut-refs-crate.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const mut refs crate`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution. It participates in a cross-crate UI-test setup.

## Important APIs/Data Structures
- `static LOCAL_FOO` is declared in `pub static LOCAL_FOO: &'static i32 = &41;`.
- `static LOCAL_BAR` is declared in `pub static LOCAL_BAR: &'static i32 = LOCAL_FOO;`.
- `static mut` is declared in `pub static mut COPY_OF_REMOTE_FOO: &'static mut i32 = unsafe { FOO };`.
- `static DOUBLE_REF` is declared in `static DOUBLE_REF: &&i32 = &&99;`.
- `static ONE_STEP_ABOVE` is declared in `static ONE_STEP_ABOVE: &i32 = *DOUBLE_REF;`.
- `static mut` is declared in `static mut DOUBLE_REF_MUT: &mut &mut i32 = &mut &mut 99;`.
- `static mut` is declared in `static mut ONE_STEP_ABOVE_MUT: &mut i32 = unsafe { *DOUBLE_REF_MUT };`.
- `fn main` is declared in `pub fn main() {`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 7 static item(s).
- runtime assertions in `main` validate the successfully compiled value path.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- `extern crate const_mut_refs_crate as other`
- `use other::{ inner::{INNER_MOD_BAR, INNER_MOD_FOO}, BAR, FOO, };`
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- It declares auxiliary build dependency/dependencies: `const_mut_refs_crate.rs`.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Cross-crate setup requires the auxiliary crate to stay in sync with the primary test.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `//@ aux-build:const_mut_refs_crate.rs`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
