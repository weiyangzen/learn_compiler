# Research: sources/rust/tests/ui/consts/const-adt-align-mismatch.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const adt align mismatch`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `enum Foo` is declared in `enum Foo {`.
- `static FOO` is declared in `static FOO: Foo = Foo::C;`.
- `fn main` is declared in `fn main() {`.
- Array length expressions and repeat syntax are central to the test data shape.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 static item(s).
- runtime assertions in `main` validate the successfully compiled value path.

## Dependencies
- `use std::mem;`
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#![allow(dead_code)]`; `#![allow(deprecated)]`; `#[derive(PartialEq, Debug)]`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
