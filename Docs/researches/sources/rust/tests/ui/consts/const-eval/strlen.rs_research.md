# Research: sources/rust/tests/ui/consts/const-eval/strlen.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `strlen`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `const S` is declared in `const S: &str = "foo";`.
- `const B` is declared in `pub const B: &[u8] = S.as_bytes();`.
- `const C` is declared in `pub const C: usize = B.len();`.
- `const D` is declared in `pub const D: bool = B.is_empty();`.
- `const E` is declared in `pub const E: bool = S.is_empty();`.
- `const F` is declared in `pub const F: usize = S.len();`.
- `fn foo` is declared in `pub fn foo() -> [u8; S.len()] {`.
- `fn main` is declared in `fn main() {`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 8 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- uses macro invocation `assert!`.
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
