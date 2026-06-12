# Research: sources/rust/tests/ui/consts/const-struct-offsets.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const struct offsets`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `enum Foo` is declared in `enum Foo {`.
- `struct Bar` is declared in `struct Bar {`.
- `static bar` is declared in `static bar: Bar = Bar { i: 0, v: Foo::IntVal(0) };`.
- `fn main` is declared in `pub fn main() {}`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 static item(s).

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#![allow(dead_code)]`; `#![allow(non_upper_case_globals)]`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
