# Research: sources/rust/tests/ui/consts/const-fn-type-name-any.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const fn type name any`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution. It enables unstable feature gate(s): `const_type_name`.

## Important APIs/Data Structures
- `fn type_name_wrapper` is declared in `const fn type_name_wrapper<T>(_: &T) -> &'static str {`.
- `struct Struct` is declared in `struct Struct<TA, TB, TC> {`.
- `type StructInstantiation` is declared in `type StructInstantiation = Struct<i8, f64, bool>;`.
- `const CONST_STRUCT` is declared in `const CONST_STRUCT: StructInstantiation = StructInstantiation { a: 12, b: 13.7, c: false };`.
- `const CONST_STRUCT_NAME` is declared in `const CONST_STRUCT_NAME: &'static str = type_name_wrapper(&CONST_STRUCT);`.
- `fn main` is declared in `fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 2 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.

## Dependencies
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#![feature(const_type_name)]`; `#![allow(dead_code)]`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
