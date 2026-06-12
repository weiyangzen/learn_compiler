# Research: sources/rust/tests/ui/consts/const-size_of-align_of.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const size of align of`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `fn choice_u64` is declared in `const fn choice_u64(c: bool, a: u64, b: u64) -> u64 {`.
- `fn max_usize` is declared in `const fn max_usize(a: usize, b: usize) -> usize {`.
- `fn align_to` is declared in `const fn align_to(size: usize, align: usize) -> usize {`.
- `fn packed_union_size_of` is declared in `const fn packed_union_size_of<A, B>() -> usize {`.
- `fn union_align_of` is declared in `const fn union_align_of<A, B>() -> usize {`.
- `fn union_size_of` is declared in `const fn union_size_of<A, B>() -> usize {`.
- `struct $name` is declared in `struct $name {`.
- `fn test` is declared in `fn test(u: U) {`.
- Array length expressions and repeat syntax are central to the test data shape.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- runtime assertions in `main` validate the successfully compiled value path.

## Dependencies
- `use std::mem;`
- uses macro invocation `assert_eq!`.
- uses macro invocation `fake_union!`.
- uses macro invocation `macro_rules!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#![allow(dead_code)]`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
