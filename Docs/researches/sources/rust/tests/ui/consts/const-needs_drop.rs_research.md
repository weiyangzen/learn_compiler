# Research: sources/rust/tests/ui/consts/const-needs_drop.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const needs drop`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `struct Trivial` is declared in `struct Trivial(u8, f32);`.
- `struct NonTrivial` is declared in `struct NonTrivial(u8, String);`.
- `const CONST_U8` is declared in `const CONST_U8: bool = mem::needs_drop::<u8>();`.
- `const CONST_STRING` is declared in `const CONST_STRING: bool = mem::needs_drop::<String>();`.
- `const CONST_TRIVIAL` is declared in `const CONST_TRIVIAL: bool = mem::needs_drop::<Trivial>();`.
- `const CONST_NON_TRIVIAL` is declared in `const CONST_NON_TRIVIAL: bool = mem::needs_drop::<NonTrivial>();`.
- `static STATIC_U8` is declared in `static STATIC_U8: bool = mem::needs_drop::<u8>();`.
- `static STATIC_STRING` is declared in `static STATIC_STRING: bool = mem::needs_drop::<String>();`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 4 named const item(s).
- defines 4 static item(s).
- runtime assertions in `main` validate the successfully compiled value path.

## Dependencies
- `use std::mem;`
- uses macro invocation `assert!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#[allow(dead_code)]`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
