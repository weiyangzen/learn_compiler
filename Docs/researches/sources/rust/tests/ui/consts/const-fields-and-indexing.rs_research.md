# Research: sources/rust/tests/ui/consts/const-fields-and-indexing.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const fields and indexing`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `const x` is declared in `const x : [isize; 4] = [1,2,3,4];`.
- `static p` is declared in `static p : isize = x[2];`.
- `const y` is declared in `const y : &'static [isize] = &[1,2,3,4];`.
- `static q` is declared in `static q : isize = y[2];`.
- `struct S` is declared in `struct S {a: isize, b: isize}`.
- `const s` is declared in `const s : S = S {a: 10, b: 20};`.
- `static t` is declared in `static t : isize = s.b;`.
- `struct K` is declared in `struct K {a: isize, b: isize, c: D}`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 4 named const item(s).
- defines 4 static item(s).
- runtime assertions in `main` validate the successfully compiled value path.

## Dependencies
- uses macro invocation `assert_eq!`.
- uses macro invocation `println!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#![allow(dead_code)]`; `#![allow(non_upper_case_globals)]`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
