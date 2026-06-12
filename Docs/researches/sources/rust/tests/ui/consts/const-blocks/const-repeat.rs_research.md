# Research: sources/rust/tests/ui/consts/const-blocks/const-repeat.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const repeat`. It is scoped to `sources/rust/tests/ui/consts/const-blocks` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `const EMPTY` is declared in `const EMPTY: Vec<i32> = Vec::new();`.
- `fn bar` is declared in `pub fn bar() -> [Vec<i32>; 2] {`.
- `struct Bomb` is declared in `struct Bomb;`.
- `impl` block exercises trait/type behavior through `impl Drop for Bomb {`.
- `fn drop` is declared in `fn drop(&mut self) {`.
- `const BOOM` is declared in `const BOOM: Bomb = Bomb;`.
- `fn main` is declared in `fn main() {`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 2 named const item(s).
- panic paths exercise const-eval or diagnostic behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- uses macro invocation `BOOM!`.
- uses macro invocation `panic!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
