# Research: sources/rust/tests/ui/consts/const-eval/generic-slice.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `generic slice`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `struct Generic` is declared in `struct Generic<'a, T>(std::marker::PhantomData<&'a T>);`.
- `impl` block exercises trait/type behavior through `impl<'a, T: 'static> Generic<'a, T> {`.
- `const EMPTY_SLICE` is declared in `const EMPTY_SLICE: &'a [T] = {`.
- `const EMPTY_SLICE_REF` is declared in `const EMPTY_SLICE_REF: &'a &'static [T] = {`.
- `static mut` is declared in `static mut INTERIOR_MUT_AND_DROP: &'static [std::cell::RefCell<Vec<i32>>] = {`.
- `static mut` is declared in `static mut INTERIOR_MUT_AND_DROP_REF: &'static &'static [std::cell::RefCell<Vec<i32>>] = {`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 2 named const item(s).
- defines 2 static item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//~^ ERROR `x` does not live long enough`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
