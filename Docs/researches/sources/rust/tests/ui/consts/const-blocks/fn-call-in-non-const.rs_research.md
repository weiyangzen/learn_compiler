# Research: sources/rust/tests/ui/consts/const-blocks/fn-call-in-non-const.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `fn call in non const`. It is scoped to `sources/rust/tests/ui/consts/const-blocks` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `struct Bar` is declared in `struct Bar;`.
- `fn no_copy` is declared in `const fn no_copy() -> Option<Bar> {`.
- `fn copy` is declared in `const fn copy() -> u32 {`.
- `fn main` is declared in `fn main() {`.
- Array length expressions and repeat syntax are central to the test data shape.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- inline diagnostic annotations bind expected diagnostics to precise source spans.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//~^ ERROR the trait bound `Bar: Copy` is not satisfied`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
