# Research: sources/rust/tests/ui/consts/const-item-with-block-body/static.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `static`. It is scoped to `sources/rust/tests/ui/consts/const-item-with-block-body` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `trait Value` is declared in `pub trait Value { //~ WARN trait `Value` is never used`.
- `fn value` is declared in `fn value(&self) -> usize;`.
- `static BLOCK_USE` is declared in `static BLOCK_USE: usize = {`.
- `static BLOCK_STRUCT_DEF` is declared in `static BLOCK_STRUCT_DEF: usize = {`.
- `struct Foo` is declared in `struct Foo {`.
- `static BLOCK_FN_DEF` is declared in `static BLOCK_FN_DEF: fn(usize) -> usize = {`.
- `fn foo` is declared in `fn foo(a: usize) -> usize {`.
- `static BLOCK_MACRO_RULES` is declared in `static BLOCK_MACRO_RULES: usize = {`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 4 static item(s).
- runtime assertions in `main` validate the successfully compiled value path.
- inline diagnostic annotations bind expected diagnostics to precise source spans.

## Dependencies
- `use foo::Value;`
- uses macro invocation `assert_eq!`.
- uses macro invocation `baz!`.
- uses macro invocation `macro_rules!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#![allow(unused_imports)]`; `pub trait Value { //~ WARN trait `Value` is never used`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
