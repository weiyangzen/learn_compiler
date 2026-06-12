# Research: sources/rust/tests/ui/consts/const-blocks/fn-call-in-const.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `fn call in const`. It is scoped to `sources/rust/tests/ui/consts/const-blocks` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `struct Bar` is declared in `struct Bar;`.
- `fn type_no_copy` is declared in `const fn type_no_copy() -> Option<Bar> {`.
- `fn type_copy` is declared in `const fn type_copy() -> u32 {`.
- `const _` is declared in `const _: [u32; 2] = [type_copy(); 2];`.
- `const _` is declared in `const _: [Option<Bar>; 2] = [const { type_no_copy() }; 2];`.
- `fn main` is declared in `fn main() {}`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 2 named const item(s).
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#![allow(unused)]`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
