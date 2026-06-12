# Research: sources/rust/tests/ui/consts/const-int-arithmetic-overflow.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const int arithmetic overflow`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `fn add` is declared in `const fn add(x: i8, y: i8) -> i8 { x+y }`.
- `fn sub` is declared in `const fn sub(x: i8, y: i8) -> i8 { x-y }`.
- `fn mul` is declared in `const fn mul(x: i8, y: i8) -> i8 { x*y }`.
- `fn neg` is declared in `const fn neg(x: i8) -> i8 { -x }`.
- `fn main` is declared in `fn main() {`.
- `const ADD_OFLOW` is declared in `const ADD_OFLOW: i8 = add(100, 100);`.
- `const SUB_OFLOW` is declared in `const SUB_OFLOW: i8 = sub(100, -100);`.
- `const MUL_OFLOW` is declared in `const MUL_OFLOW: i8 = mul(-100, -2);`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 4 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.

## Dependencies
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Sensitive to diagnostic wording and span placement for arithmetic or indexing failures.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `//@ compile-flags: -O`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
