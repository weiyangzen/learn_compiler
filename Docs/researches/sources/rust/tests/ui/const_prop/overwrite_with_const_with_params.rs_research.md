# Research: sources/rust/tests/ui/const_prop/overwrite_with_const_with_params.rs

## Purpose
This Rust UI test covers MIR constant propagation behavior for `overwrite with const with params`. It is scoped to `sources/rust/tests/ui/const_prop` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `struct SizeOfConst` is declared in `struct SizeOfConst<T>(std::marker::PhantomData<T>);`.
- `impl` block exercises trait/type behavior through `impl<T> SizeOfConst<T> {`.
- `const SIZE` is declared in `const SIZE: usize = std::mem::size_of::<T>();`.
- `fn size_of` is declared in `fn size_of<T>() -> usize {`.
- `fn main` is declared in `fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- MIR const-prop optimizations must not turn a regression test into an ICE or miscompile.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ compile-flags: -O`; `//@ run-pass`; `#![allow(unused_assignments)]`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
