# Research: sources/rust/tests/ui/consts/const-eval/const-eval-overflow-2.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `const eval overflow 2`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `const NEG_128` is declared in `const NEG_128: i8 = -128;`.
- `const NEG_NEG_128` is declared in `const NEG_NEG_128: i8 = -NEG_128; //~ ERROR overflow`.
- `fn main` is declared in `fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 2 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- match expressions test pattern, discriminant, or value selection behavior.

## Dependencies
- `use std::fmt;`
- `use std::{i8, i16, i32, i64, isize};`
- `use std::{u8, u16, u32, u64, usize};`
- uses macro invocation `println!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to diagnostic wording and span placement for arithmetic or indexing failures.

## Test/Build Signals
- Compiletest directives/annotations observed: `#![allow(unused_imports, warnings)]`; `const NEG_NEG_128: i8 = -NEG_128; //~ ERROR overflow`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
