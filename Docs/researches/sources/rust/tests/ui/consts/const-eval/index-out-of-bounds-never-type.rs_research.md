# Research: sources/rust/tests/ui/consts/const-eval/index-out-of-bounds-never-type.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `index out of bounds never type`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `never_type`.

## Important APIs/Data Structures
- `struct PrintName` is declared in `struct PrintName<T>(T);`.
- `impl` block exercises trait/type behavior through `impl<T> PrintName<T> {`.
- `const VOID` is declared in `const VOID: ! = { let x = 0 * std::mem::size_of::<T>(); [][index] };`.
- `fn f` is declared in `fn f<T>() {`.
- `fn main` is declared in `pub fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Sensitive to diagnostic wording and span placement for arithmetic or indexing failures.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ build-fail`; `//@ ignore-parallel-frontend post-monomorphization errors`; `#![warn(unconditional_panic)]`; `#![feature(never_type)]`; `//~^ ERROR index out of bounds: the length is 0 but the index is 0`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
