# Research: sources/rust/tests/ui/const-generics/uninferred-consts-during-codegen-2.rs

## Purpose
This Rust UI test covers const generics behavior for `uninferred consts during codegen 2`. It is scoped to `sources/rust/tests/ui/const-generics` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `struct Array` is declared in `struct Array<T>(T);`.
- `impl` block exercises trait/type behavior through `impl<T: fmt::Debug, const N: usize> fmt::Debug for Array<[T; N]> {`.
- `fn fmt` is declared in `fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {`.
- `fn main` is declared in `fn main() {`.
- Array length expressions and repeat syntax are central to the test data shape.

## Control Flow
- contains `fn main` as the compiletest entry point.
- runtime assertions in `main` validate the successfully compiled value path.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- `use std::fmt;`
- uses macro invocation `assert_eq!`.
- uses macro invocation `format!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Const-generic inference, normalization, and parameter ordering changes can alter type-check results.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
