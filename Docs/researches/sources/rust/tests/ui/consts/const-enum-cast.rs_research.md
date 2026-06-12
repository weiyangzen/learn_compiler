# Research: sources/rust/tests/ui/consts/const-enum-cast.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const enum cast`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `enum A` is declared in `enum A { A1, A2 }`.
- `enum B` is declared in `enum B { B1=4, B2=2 }`.
- `enum Aligned` is declared in `enum Aligned {`.
- `const X` is declared in `const X: u8 = {`.
- `fn main` is declared in `pub fn main () {`.
- `static c1` is declared in `static c1: isize = A::A2 as isize;`.
- `static c2` is declared in `static c2: isize = B::B2 as isize;`.
- `static c1_2` is declared in `static c1_2: isize = { let v = A::A1; v as isize };`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 named const item(s).
- defines 4 static item(s).
- runtime assertions in `main` validate the successfully compiled value path.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#![allow(non_upper_case_globals)]`; `#[allow(dead_code)]`; `#[repr(align(8))]`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
